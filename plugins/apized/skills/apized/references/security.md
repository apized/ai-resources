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
For server-assigned ownership on a generated create endpoint, use a scalar owner ID. A relationship field such as `@ManyToOne User user`, even with `@JsonProperty(READ_ONLY)`, can cause Micronaut ModelSerde to bind a caller-provided UUID into `User` and reject the request with HTTP 400 **before** `preCreate` runs.

```java
@JsonIgnore                       // never supplied by or returned to callers
@Owner(actions = { Action.GET })
@Column(name = "user_id")         // explicit when the naming strategy is uncertain
private UUID userId;
```

Set `userId` from the authenticated user in `preCreate` and mark `"userId"` touched. This scalar mapping normally uses the same snake-case `user_id` column as a relationship would, but verify or explicitly set `@Column(name = "user_id")` when changing mappings or using a non-default naming strategy. Use a relationship owner only after verifying that its exact framework/serde mapping safely rejects client input without attempting relationship deserialization.

The `fields` value in `@Permission` supports a `"field.VALUE"` syntax to make permissions conditional on a field's current value:

```java
// Owner can update the order, but only the listed fields, and status only when set to COMPLETE
@Owner(
  actions = { Action.LIST, Action.GET, Action.CREATE },
  permissions = @Permission(
    action = Action.UPDATE,
    fields = { "status.COMPLETE", "orderItems", "customer", "paymentMethod", "metadata" }
  )
)
private UUID owner;
```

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
3. GET/LIST (including `?fields=key,secretHash,userId`) must never expose the secret or hash. A null or omitted `key` is acceptable on later reads. Enforce owner-scoped LIST with a query/filter or explicit authorization policy; do not assume GET ownership automatically filters every collection.
4. Verify foreign-owner GET/DELETE, malformed/missing credentials, and client attempts to set `userId`, `secretHash`, or `key` cannot grant access or override server-derived values. DELETE must revoke subsequent authentication; UPDATE must not be exposed.
5. Repeat secret-return and authorization checks via generated MCP tools, and confirm audit/event/log output contains no sensitive values.

### 2. PermissionEnricher (model-scoped)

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
