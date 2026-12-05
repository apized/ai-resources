# Apized Security

## Security & Permissions

Permission format: `{slug}.{entity}.{action}[.{id}][.{field}][.{value}]` — wildcards supported.

| Permission | Meaning |
|---|---|
| `*` | God permission — anything on any service |
| `sample` | Everything in the sample service |
| `sample.organization` | All operations on all organizations |
| `sample.organization.create` | Can create organizations |
| `sample.organization.update.{id}` | Can update specific organization |
| `sample.organization.update.*.name` | Can update name of any organization |
| `sample.address.update.*.country.PT` | Can update any address country to PT only |

Generated CRUD permission checks run at the service layer for the action model, with field/value checks for touched fields on writes. Do not assume model drilling independently authorizes every nested related model or field: protect sensitive relation fields explicitly (for example, with serialization annotations, dedicated DTOs/endpoints, or additional authorization logic) and test drilled responses with least-privilege users.

**Configuration:**
```yaml
apized:
  slug: myapp          # REQUIRED — used as the first segment of all permission strings
  cookie: token        # cookie name for token auth (default: token)
  token: ${APP_TOKEN}  # this service's own identity token for inter-service calls (federation, RabbitMQ, ESB); required when security is enabled
  exclusions:          # paths that bypass security/filter processing
    - /health.*
    - /swagger.*
```

**Authentication:** `Authorization: Bearer <token>` header, or cookie (name set by `apized.cookie`).

**UserResolver:** A `UserResolver` supplies the request user. The framework ships `MemoryUserResolver` as a component; it ignores the token and returns one administrator with `["*"]`. Because its presence also activates the framework security filter, an application that leaves this resolver active effectively grants full access to every non-excluded request. Replace or exclude it explicitly in every deployed environment and verify anonymous, malformed-token, and forbidden requests at HTTP level. The `User` object accepts a `metadata` map for carrying extra data (for example, external system IDs) through the request lifecycle.

**Micronaut:**
```java
@Singleton
@Replaces(MemoryUserResolver.class)
public class DBUserResolver implements UserResolver {
  @Override
  public User getUser(String token) {
    return User.builder()
      .id(userId)
      .name("Alice Smith")                          // full display name
      .username("user@example.com")
      .permissions(permissions)                     // direct permission strings
      .roles(roles)                                 // optional; isAllowed() checks roles too
      .metadata(Map.of("stripeCustomerId", stripeId))
      .build();
  }
}
```

**Spring:**
```java
@Component
@Primary
public class DBUserResolver implements UserResolver {
  @Override
  public User getUser(String token) {
    return User.builder()
      .id(userId)
      .name("Alice Smith")                          // full display name
      .username("user@example.com")
      .permissions(permissions)                     // direct permission strings
      .roles(roles)                                 // optional; isAllowed() checks roles too
      .metadata(Map.of("stripeCustomerId", stripeId))
      .build();
  }
}
```

> **Deployment requirement:** Ensure exactly one effective resolver is selected by the DI container. In Micronaut, replace `MemoryUserResolver.class`; in Spring, make the production resolver primary or explicitly exclude the memory resolver. Test that an invalid or missing token does not resolve to an administrator.

## Package repository credentials

Historical versions of both Apized Gradle plugins embedded a GitHub Packages credential, and Git history contains other earlier credentials. Treat all affected credentials as exposed: their owners should revoke or rotate them, then use consumer-provided, least-privilege package-read credentials. Removing values from current source does not remove them from history, tags, clones, caches, or published artifacts. Never reproduce credential values in documentation, tests, or logs.

The 2.0.4-SNAPSHOT development implementation no longer supplies embedded credentials and both plugins add the Apized GitHub Packages repository. Configure that existing repository with credentials from environment variables or Gradle properties when authentication is required rather than assuming a duplicate repository declaration is necessary. Verify the behavior for the selected release and avoid committing credentials.

## Integrating apized-auth

Distinguish the application-side apized-auth HTTP client from the separate identity service it calls. For the intended release, inspect the versioned upstream build and publication configuration to identify the client artifact and its repository; verify that the exact artifact and version can actually be resolved. Do not assume Maven Central availability or treat a coordinate inferred from source as proof of publication.

Compare the client's Apized dependency version with the application's version, inspect the resolved dependency tree, and verify runtime behavior rather than assuming compatibility. If package access or resolution is blocked, report the exact repository, version, and failure without exposing credentials. Preserve existing fail-closed security guards; do not silently copy or reimplement the client.

Test which resolver the container selects and exercise real HTTP authentication with valid, missing, invalid, and authenticated-but-forbidden credentials, as well as an unavailable identity service. Verify failures remain fail-closed; synthetic resolver tests alone do not prove this integration. Before production, inspect the version's actual request paths and assess any tokens in those paths against application, proxy, access-log, tracing, and observability logging; prevent sensitive values from being recorded.

You can also execute code as a specific user via `userResolver.runAs()`:

```java
userResolver.runAs(targetUser, () -> {
  // all ApizedContext.getSecurity() calls inside here see targetUser
  orderService.create(order);
});
```

```java
// Manual permission check inside a behaviour/service:
ApizedContext.getSecurity().getUser().isAllowed("myapp.product.create");
```

**Inferred (runtime) permissions** via three mechanisms:

### 1. @Owner

Start with the existing model and permissions, not a custom behaviour or enricher. For a single owner, annotate the existing owner property and configure the required actions: the built-in owner permission enricher supplies the matching per-record permission. Do not duplicate that check in a `PermissionEnricher` or invent an ownership policy. Verify the installed version and test the actual access policy.

In Apized 2.0.3, the owner enricher reads the first `@Owner` property found, comparing a UUID value or a `Model`'s ID with the authenticated user's ID for GET, UPDATE and DELETE. It does not populate that property. LIST and CREATE infer action permissions without checking a particular record. The `actions` default includes all five actions, so specify only the intended actions.

Generated LIST queries apply automatic owner and scoped-parent filters in the inspected Micronaut `RepositoryHelper` and Spring `CriteriaHelper` (verified against 2.0.3). A model-wide GET permission bypasses the relevant owner filter; `skipAutoFilters = true` bypasses automatic filters. Inspect the target project's generated path, framework implementation and mapping, then test owner, other user, and privileged access before adding custom query logic. These filters compare owner properties to the current user; do not assume they implement an arbitrary membership policy.

```java
@Owner(actions = { Action.GET })
private UUID userId; // an existing, appropriately populated owner property
```

In the [2.0.6 Micronaut source](https://github.com/apized/apized/blob/2.0.6/micronaut/micronaut-core/src/main/java/org/apized/micronaut/server/serde/ModelSerde.java), `ModelSerde` examines `@Owner` properties after body decoding: if its UUID lookup is empty, it sets the authenticated user ID; otherwise a touched owner enters a separate permission check. This is serde behavior, not owner-enricher assignment; it is not proof for other engines, direct service calls, relationship owners, or a particular installed artifact. Inspect the resolved release and generated deserializer, and test the exact mapping, including ignored/read-only fields, explicit null, supplied owner, and privileged and unprivileged callers. Do not assume a creation behaviour is required or that all spoofed values are silently ignored.

Determine separately how the owner is assigned and protected from client tampering. The auto-fill branch does not add the property to the touched list. Verify persisted ownership through an authorized create and subsequent database read for the actual version, engine and mapping; source inspection alone does not establish whether explicit touch tracking is needed. Test omitted, supplied and changed owner values with distinct users, including privileged users. Reuse an existing trusted assignment when available. `BaseModel.createdBy` is populated on persistence, but is not itself annotated `@Owner` in 2.0.3; do not assume an inherited field can be annotated from a subclass. If tests show a custom `preCreate` assignment is required, set the authenticated user ID and mark the property touched. In Micronaut, a relationship field such as `@ManyToOne User user`, even with `@JsonProperty(READ_ONLY)`, can attempt to deserialize a caller-provided UUID and fail before `preCreate`; verify the exact mapping and serde behavior. For a scalar mapping, explicitly set the column name when the naming strategy is uncertain.

Membership is a separate policy: in 2.0.3 a single UUID/model owner check does not query membership tables. Operation authorization and LIST row filtering are separate: ID-specific GET permissions granted by an enricher do not imply that generated LIST includes those IDs. A reported 2.0.6 consumer experiment returned zero rows for a non-owner member after removing its custom LIST extension even with the permission enricher retained; this is a consumer observation, not an independently reproduced framework test. First check whether existing scoped permissions or another supported mechanism already supplies the required access. Only if the required policy is not covered, investigate a repository extension before a custom controller or framework hook. Test owner, non-owner member, outsider and global identities; enforce the policy on rows and totals before pagination.

**Field-scoped permissions:** In the inspected 2.0.3 enricher, the `permissions` fallback constructs field permissions without calling `currentUserIsOwner`, and does not filter entries by their declared action. Do not rely on that branch to enforce owner-only or action-specific restrictions without verifying the exact installed implementation and testing non-owner and cross-action denial. Use explicit authorization for the required policy if those tests fail.

### Security-sensitive generated model: one-time API key

Keep ordinary lifecycle operations on generated CRUD, omit UPDATE, and disable automatic audit/events for the secret-bearing model. This Micronaut recipe uses Jackson property annotations and JPA `@Transient` (not the Java `transient` modifier):

```java
@Entity
@Getter @Setter
@Apized(
  operations = {Action.LIST, Action.GET, Action.CREATE, Action.DELETE},
  audit = false,
  event = false
)
public class ApiKey extends BaseModel {
  @NotBlank
  private String name;

  @JsonIgnore
  @Owner(actions = {Action.GET, Action.DELETE})
  @Column(name = "user_id")
  private UUID userId;

  @JsonIgnore
  @Column(name = "secret_hash")
  private String secretHash;

  @Transient
  @JsonProperty(access = JsonProperty.Access.READ_ONLY)
  private String key;
}
```

```java
@Singleton
@Behaviour(
  model = ApiKey.class,
  layer = Layer.SERVICE,
  when = {When.BEFORE, When.AFTER},
  actions = {Action.CREATE, Action.GET, Action.LIST, Action.DELETE}
)
public class ApiKeyBehaviour implements BehaviourHandler<ApiKey> {
  private final SecureRandom random = new SecureRandom();

  @Override
  public void preCreate(Execution<ApiKey> execution, ApiKey input) {
    byte[] bytes = new byte[32];
    random.nextBytes(bytes);
    String secret = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
    input.setUserId(ApizedContext.getSecurity().getUser().getId());
    input.setSecretHash(hash(secret));
    input.setKey(secret);
    input._getModelMetadata().getTouched().addAll(List.of("userId", "secretHash"));
  }

  @Override
  public void postCreate(Execution<ApiKey> execution, ApiKey input, ApiKey output) {
    // Persistence may return a different instance; copy only for this response.
    output.setKey(input.getKey());
  }

  @Override
  public void postGet(Execution<ApiKey> execution, UUID id, ApiKey output) {
    output.setKey(null);
  }

  @Override
  public void postList(Execution<ApiKey> execution, Page<ApiKey> output) {
    output.getContent().forEach(it -> it.setKey(null));
  }

  @Override
  public void postDelete(Execution<ApiKey> execution, UUID id, ApiKey output) {
    output.setKey(null);
  }

  private String hash(String secret) {
    try {
      byte[] digest = MessageDigest.getInstance("SHA-256")
        .digest(secret.getBytes(StandardCharsets.UTF_8));
      return HexFormat.of().formatHex(digest);
    } catch (NoSuchAlgorithmException e) {
      throw new IllegalStateException("SHA-256 unavailable", e);
    }
  }
}
```

Use `java.security` (`SecureRandom`, `MessageDigest`, `NoSuchAlgorithmException`), `java.nio.charset.StandardCharsets`, and `java.util` (`Base64`, `HexFormat`, `List`, `UUID`) imports; `HexFormat` requires Java 17+. SHA-256 here is for a high-entropy random token, **not** for user passwords. Authentication must hash the presented key using the same encoding, resolve an active persisted key, and fail closed for invalid/revoked keys. Never log the raw key, bearer header, or hash.

`@JsonIgnore` protects response serialization; it does **not** by itself prevent audit/event snapshots from recording secrets or hashes. Keep `audit = false, event = false` for this recipe. If those trails are required, explicitly apply `@AuditIgnore` and `@EventIgnore` to both sensitive properties and test all emitted payloads. Publish only deliberately sanitized metadata.

End-to-end validation:

1. Authenticate an authorized creator and `POST /apiKeys` with only `{ "name": "automation" }`. Assert a persisted ID and a one-time `key`, with no `userId` or `secretHash` in the response.
2. Read the row through test-only support to verify `user_id` and `secret_hash` were persisted; authenticate using the returned key through the real resolver. A direct behaviour unit test cannot prove touched-field persistence.
3. GET/LIST (including `?fields=key,secretHash,userId`) must never expose the secret or hash. A null or omitted `key` is acceptable on later reads. Verify the generated owner auto-filter and its permission bypass conditions on LIST; see the ownership guidance above.
4. Verify foreign-owner GET/DELETE, malformed/missing credentials, and client attempts to set `userId`, `secretHash`, or `key` cannot grant access or override server-derived values. DELETE must revoke subsequent authentication; UPDATE must not be exposed.
5. Repeat secret-return and authorization checks via generated MCP tools, and confirm audit/event/log output contains no sensitive values.

### 2. PermissionEnricher (model-scoped)

Use a custom enricher only for a policy not already supplied by `@Owner` or existing permissions. This illustrative owner check demonstrates the extension API; for ordinary single-owner access, use `@Owner` instead.

**Mandatory invariants are not inferred grants.** In the inspected [permission check](https://github.com/apized/apized/blob/2.0.6/core/src/main/java/org/apized/core/security/CheckPermissionBehaviour.java), enrichers run only when the user's existing permission does not already allow the action. Enforce required tenant, route/body consistency and other invariants in a separately verified execution path that also runs for direct, role-based and wildcard grants. Test those invariants over HTTP with both least-privilege and privileged users, including deserialization-time access; confirm the target release's interception and transaction boundaries.

**Micronaut:**
```java
@Singleton
@PermissionEnricher(Booking.class)
public class BookingPermissionEnricher implements PermissionEnricherHandler<Booking> {
  @Inject BookingRepository bookingRepository;
  @Inject ApizedConfig config;

  @Override
  public boolean enrich(Class<Model> type, Action action, Execution<Booking> execution) {
    User user = ApizedContext.getSecurity().getUser();
    Booking booking = bookingRepository.get(execution.getId()).orElseThrow();
    if (booking.getOwner().equals(user.getId())) {
      user.getInferredPermissions().add(config.getSlug() + ".booking.get." + booking.getId());
      return true;
    }
    return false;
  }
}
```

**Spring:**
```java
@Component
@PermissionEnricher(Booking.class)
public class BookingPermissionEnricher implements PermissionEnricherHandler<Booking> {
  @Autowired BookingRepository bookingRepository;
  @Autowired ApizedConfig config;

  @Override
  public boolean enrich(Class<Model> type, Action action, Execution<Booking> execution) {
    User user = ApizedContext.getSecurity().getUser();
    Booking booking = bookingRepository.get(execution.getId()).orElseThrow();
    if (booking.getOwner().equals(user.getId())) {
      user.getInferredPermissions().add(config.getSlug() + ".booking.get." + booking.getId());
      return true;
    }
    return false;
  }
}
```

### 3. Server Filter (global)

**Micronaut:**
```java
@ServerFilter(Filter.MATCH_ALL_PATTERN)
class MyPermissionFilter extends ApizedServerFilter {
  @RequestFilter
  @ExecuteOn(TaskExecutors.BLOCKING)
  void filterRequest(HttpRequest<?> request) {
    if (shouldExclude(request.getServletPath())) return;
    User user = ApizedContext.getSecurity().getUser();
    // add to user.getInferredPermissions() based on path variables etc.
  }
  @Override public int getOrder() { return ServerFilterPhase.SECURITY.after(); }
}
```

**Spring:**
```java
@Component
class MyPermissionFilter extends ApizedServerFilter {
  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
      throws ServletException, IOException {
    if (!shouldExclude(request.getServletPath())) {
      User user = ApizedContext.getSecurity().getUser();
      // add to user.getInferredPermissions() based on path variables etc.
    }
    chain.doFilter(request, response);
  }
  // Built-in order: HttpRequestFilter=1, SecurityFilter=2, SerdeFilter=3 — run after security
  @Override public int getOrder() { return 4; }
}
```
