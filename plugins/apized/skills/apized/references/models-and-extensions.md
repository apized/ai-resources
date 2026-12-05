# Apized Models And Extensions

## Model Definition

```java
@Entity
@Getter @Setter
@Apized(
  layers = {Layer.CONTROLLER, Layer.SERVICE, Layer.REPOSITORY},
  operations = {Action.LIST, Action.GET, Action.CREATE, Action.UPDATE, Action.DELETE},
  audit = true,
  event = true,
  maxPageSize = 50,
  mcp = true,
  extensions = MyRepositoryExtension.class
)
public class Product extends BaseModel {
  @NotBlank
  private String name;

  private BigDecimal price;

  @ManyToOne
  private Category category;

  @OneToMany(mappedBy = "product", orphanRemoval = true)
  private List<Review> reviews;
}
```

**Rules:**
- Extend `BaseModel` (provides an `id` UUID primary key, a JPA `@Version` field for optimistic concurrency, audit fields, and a JSON-like `metadata` map). When a client supplies `version` in an update body, normal JPA optimistic-lock checking can detect stale state; when it is omitted, the deserializer preserves the currently loaded entity version. There is no additional framework-level optimistic lock.
- Annotate with `@Entity` (JPA) and `@Apized`
- Use Lombok `@Getter @Setter`
- `layers` controls which classes are generated. Default: all three (`CONTROLLER`, `SERVICE`, `REPOSITORY`). Omit a layer to suppress it — e.g. `layers = {Layer.SERVICE, Layer.REPOSITORY}` generates no HTTP endpoints, useful for internal-only models.
- `operations` controls which CRUD endpoints are exposed. Default: all five (`LIST`, `GET`, `CREATE`, `UPDATE`, `DELETE`).
- Request bodies for `CREATE` and `UPDATE` are automatically validated with Bean Validation (`@Valid`). Annotate model fields with `@NotBlank`, `@NotNull`, `@Size`, etc. as needed.
- An owning-side `@ManyToMany` relationship (`mappedBy` absent) is reconciled automatically when that relationship is included in the create/update body: Apized computes join-table additions and removals from the submitted collection. Verify ownership and cascade configuration before relying on this: `CascadeType.ALL`/`REMOVE` can delete removed related models, and `@OneToMany(orphanRemoval = true)` can delete detached children.
- `mcp` — when `true` (default), generates a `{Type}McpTools` bean that exposes all enabled CRUD operations as MCP tool calls. Set `mcp = false` to suppress generation for a specific model. Requires `micronaut-mcp` / `spring-mcp` on the classpath to activate.
- `extensions` accepts an array — pass multiple extension classes: `extensions = {RepoExtension.class, ServiceExtension.class}`.
- Use `scope` in `@Apized` to define the parent model and establish a hierarchy (used for endpoint URL nesting and integration test tooling). The inspected Micronaut and Spring deserializers also resolve a matching parent property from the request path or nested context; check the target mapping and version before adding custom parent assignment. Body processing follows scope resolution, so test conflicting parent values and cross-scope access rather than treating scope as proof of authorization or immutable association:

```java
@Entity
@Apized(scope = Organization.class)
public class Department extends BaseModel { ... }
```

Generated controller routes use the pluralized, lower-camel model name: `GET /products`, `GET /products/{id}`, `POST /products`, `PUT /products/{id}`, and `DELETE /products/{id}` for enabled operations. Inner capitals are preserved, so `ApiKey` generates `/apiKeys`, **not** `/api-keys`. Generated source may declare `POST /apiKeys/`, but the route accepts `/apiKeys`; compile and inspect the generated controller or OpenAPI rather than guessing a route. A scoped `Department` under `Organization` is generated under `/organizations/{organizationId}/departments`. Although `scope` is declared as an array and the processor computes candidate paths, the current controller templates bind only the first generated path; do not rely on multiple scope alternatives being exposed simultaneously.

For an existing composite-key association being made into an Apized resource, inspect the installed contract before designing its migration: the inspected `Model` interface, generated controller and repository CRUD APIs use a UUID ID, so a composite key cannot simply substitute for that API identifier. A separate UUID ID with a database unique constraint on the original business pair is one possible design; verify existing references, backfill, duplicates and rollout with a forward-only migration. A consumer team reports a passing scoped DELETE-only membership implementation using this approach, with HTTP coverage for parent mismatch, wildcard outsider, transactional rollback and owner-change concurrency; the suite used synthetic authentication. Its generated service still exposed internal CRUD methods despite HTTP operation restrictions. This is consumer-reported evidence, not proof for other projects or real authentication: inspect and secure all reachable service paths. For DELETE, `BehaviourHandler.preDelete(Execution<T>, UUID)` receives an ID, not an input model, and `postDelete` receives the output; inspect generated dispatch and transactions before implementing invariants. Test mismatched parent/child routes, privileged access, deletion hooks, rollback and concurrent changes through HTTP; route scoping alone does not establish authorization.

## Service Extensions

Add custom methods to the generated service, or override standard CRUD actions. The extension must be a concrete bean — the generated service injects it and delegates calls to it.

```java
@Singleton   // @Component for Spring
@Apized.Extension(layer = Layer.SERVICE)
public class ProductServiceExtension {
  public BigDecimal calculateDiscountedPrice(Product product, double discountPct) {
    return product.getPrice().multiply(BigDecimal.valueOf(1 - discountPct));
  }
}
```

Reference it via `@Apized(extensions = ProductServiceExtension.class)`. The generated `ProductService` will inject this bean and expose `calculateDiscountedPrice` as a public method, available to all behaviours that inject `ProductService`.

Use `@Apized.Extension.Action` to replace a standard CRUD action entirely:

```java
@Singleton   // @Component for Spring
@Apized.Extension(layer = Layer.SERVICE)
public class ProductServiceExtension {
  @Inject ProductRepository repository;

  @Apized.Extension.Action(Action.LIST)
  public Page<Product> list(int page, int pageSize, List<SearchTerm> search, List<SortTerm> sort) {
    // custom list logic — replaces the generated list method
    return repository.findActiveProducts(page, pageSize);
  }
}
```

## Repository Extensions

Add custom queries by creating an interface and referencing it in `@Apized(extensions = ...)`. As an application design preference, keep SQL and database access in repositories: behaviours, permission enrichers and controllers delegate to generated repositories or repository extensions. Expose primitive query methods from the repository; place authorization decisions and branching among queries in a service, policy, behaviour or enricher as appropriate. For fixed lookups such as owner/member existence, prefer derived methods or parameterized repository `@Query` methods over manually opening JDBC connections and building statements when they satisfy the requirements; preserve database-side authorization predicates and transaction and row-lock semantics. Verify execution during deserialization, concurrent updates, and cross-tenant access through HTTP rather than assuming a repository method or query automatically authorizes rows. Dynamic paginated LIST queries require separate row, count, search and sort verification. Name lifecycle handlers with a `Behaviour` suffix and permission enrichers with a `PermissionEnricher` suffix, following the target project's naming conventions.

```java
@Apized.Extension(layer = Layer.REPOSITORY)
public interface ProductRepositoryExtension {
  List<Product> findByCategory(UUID categoryId);

  Page<Product> findByPriceGreaterThan(BigDecimal price, Pageable pageable);
}
```

Before proposing a framework predicate hook or custom controller for row-scoped LIST, investigate a repository extension and inspect the generated controller, service, repository and every exposed overload. A reported isolated Micronaut 2.0.6 consumer experiment overriding the paginated repository list retained the generated HTTP path and passed that consumer's suite, but hardcoded the slug and generated an additional public five-argument service delegation; it is feasibility evidence, not a production recipe. Establish safe access to configured `apized.slug`, test a non-default slug, and verify dispatch, interception and fail-closed authorization for every overload and caller. Apply the same row policy to count and content before pagination; preserve automatic scope/owner restrictions, search and sorting only where verified safe. See [Security](security.md#1-owner) and [Testing](testing.md).

Use `exclude` to suppress generated methods you don't want (works on any layer):
```java
@Apized.Extension(layer = Layer.REPOSITORY, exclude = {"someGeneratedMethod"})
```

## Behaviours

Implement custom logic before/after any CRUD operation. Behaviours must be registered as beans — `@Singleton` in Micronaut, `@Component` in Spring:

```java
@Singleton   // @Component for Spring
@Behaviour(
  model = Product.class,
  layer = Layer.SERVICE,
  when = {When.BEFORE, When.AFTER},
  actions = {Action.CREATE, Action.UPDATE},
  order = 100   // lower runs first
)
public class ProductValidationBehaviour implements BehaviourHandler<Product> {

  // Inject dependencies normally — @Inject (Micronaut) or @Autowired (Spring)
  @Inject CategoryRepository categoryRepository;

  @Override
  public void preCreate(Execution<Product> execution, Product input) {
    // runs BEFORE create
  }

  @Override
  public void postCreate(Execution<Product> execution, Product input, Product output) {
    // runs AFTER create
  }

  // also: preList/postList, preGet/postGet, preUpdate/postUpdate, preDelete/postDelete
}
```

`Execution<T>` contains `id` (UUID), `input` (T), and `output` (T). Callback signatures vary by action: create receives `(execution, input)` before and `(execution, input, output)` after; list receives `execution` before and `(execution, Page<T> output)` after; get/delete receive `(execution, id)` before and `(execution, id, output)` after; update receives `(execution, id, input)` before and `(execution, id, input, output)` after. The route target is passed separately as `id`; do not assume it is populated on a partial request body.

### Touched fields and original state

`_getModelMetadata()` exposes two key helpers inside behaviours:

```java
@Override
public void preUpdate(Execution<Order> execution, UUID id, Order input) {
  // `id` is the route target; use it when the request body omits the model ID.
  // Check which fields were actually sent in the request
  if (input._getModelMetadata().getTouched().contains("password")) {
    input.setPassword(BCrypt.hashpw(input.getPassword(), BCrypt.gensalt()));
  }

  // Force a computed field to be persisted even if client didn't send it.
  // Use the serializer/property name, not a database column name.
  input.setVerificationCode(generateCode());
  input._getModelMetadata().getTouched().add("verificationCode");

  // Access the pre-update snapshot for delta detection
  Order original = (Order) input._getModelMetadata().getOriginal();
  if (!input.getStatus().equals(original.getStatus())) {
    // status changed — react to the transition
  }
}
```

### Generated CRUD and behaviour-owned fields

Generated create/update paths use touched-property tracking; its persistence effects depend on the version, engine and path, so do not assume every untouched value is discarded. If a `preCreate` or `preUpdate` behaviour supplies a persisted value that was not in the client body, set the value **and** mark its Java/serialized property name as touched, then verify the persisted result. For several values, `addAll` keeps the intent explicit:

```java
@Override
public void preCreate(Execution<ApiKey> execution, ApiKey input) {
  input.setUserId(ApizedContext.getSecurity().getUser().getId());
  input.setSecretHash(hash(generateOpaqueSecret()));
  input._getModelMetadata().getTouched().addAll(List.of("userId", "secretHash"));
}
```

Do not use `user_id`, `secret_hash`, or another database-column name in `touched`; those values are ignored because touched fields are model/serializer property names. Exercise this through generated HTTP CRUD rather than only unit-testing the behaviour: the generated controller/service path runs validation, permissions, deserialization, and the behaviour pipeline.

### Behaviour execution order

The `order` parameter controls execution sequence across all behaviours for the same model+action. **Lower values run first; negative values run before positive ones:**

```java
@Behaviour(model = Order.class, when = When.BEFORE, actions = Action.CREATE, order = -1000)
public class GenerateReference implements BehaviourHandler<Order> { ... }  // runs 1st

@Behaviour(model = Order.class, when = When.BEFORE, actions = Action.CREATE, order = -999)
public class EnrichFares implements BehaviourHandler<Order> { ... }  // runs 2nd

@Behaviour(model = Order.class, when = When.BEFORE, actions = Action.CREATE, order = 100)
public class ProcessPayment implements BehaviourHandler<Order> { ... }  // runs last
```

## Key Annotations Reference

| Annotation | Purpose |
|---|---|
| `@Apized` | Mark model for code generation |
| `@Apized.Extension` | Add custom methods to a generated layer |
| `@Behaviour` | Register a lifecycle hook |
| `@Federation` | Reference entity from an external API |
| `@PermissionEnricher` | Custom permission evaluation logic |
| `@AuditField` / `@AuditIgnore` | Control audit field tracking |
| `@EventField` / `@EventIgnore` | Control event field payload |
| `@Owner` | Mark ownership for permission checks |

## Key Enums

```java
Layer   → CONTROLLER, SERVICE, REPOSITORY
Action  → LIST, GET, CREATE, UPDATE, DELETE, NO_OP
When    → BEFORE, AFTER
```

## Context Access

Use `ApizedContext` (static, thread-local) inside behaviors or services:

```java
ApizedContext.getRequest()    // headers, path variables, timestamp
ApizedContext.getSecurity()   // current user, token, permissions
ApizedContext.getAudit()      // current audit entries
ApizedContext.getEvent()      // current events
ApizedContext.getFederation() // federation cache and config
ApizedContext.getSerde()      // internal framework use only — do not use in application code
```

## Generated Classes

For a model `Product`, the processor generates:
- `ProductRepository` (implements `ModelRepository<Product>`)
- `ProductService` (implements `ModelService<Product>`) — also exposes `batchCreate`, `batchUpdate`, `batchDelete` for bulk operations (service-layer only, not exposed as HTTP endpoints)
- `ProductController` (implements `ModelController<Product>`)
- `ProductDeserializer`
- `ProductMcpTools` — only when `mcp = true` (default) and `micronaut-mcp` / `spring-mcp` is on the classpath

All are annotated with `@Generated` — do not edit them directly. Use extensions and behaviors instead.

`ProductService` exposes two fetch methods with different semantics:
- `get(id)` — runs through the full behaviour pipeline (use from controllers or external callers)
- `find(id)` — bypasses behaviours and delegates directly to the repository; use it only as an internal lookup escape hatch inside behaviours to avoid recursive pipelines. Do not use it for externally observable actions that require GET behaviours or controller/service authorization behaviour.
- `searchOne(List<SearchTerm> search)` — returns `Optional<T>` for finding a single record by field criteria instead of by UUID (e.g. find a user by email)

## Triggering the Behaviour Pipeline from Custom Endpoints

Use `@MicronautBehaviourExecution` (Micronaut) or `@SpringBehaviourExecution` (Spring) to run the behaviour pipeline for a given model+layer+action from a custom controller method:

**Micronaut:**
```java
@Controller("/search/trips")
public class SuggestionsController {
  @Inject TripService service;

  @Get
  @MicronautBehaviourExecution(execution =
    @BehaviourExecution(model = Trip.class, layer = Layer.CONTROLLER, action = Action.LIST)
  )
  public Page<Trip> suggest(@QueryValue String location) {
    List<SearchTerm> search = List.of(
      SearchTerm.builder().field("origin").op(SearchOperation.like).value(location).build()
    );
    return service.list(1, 10, search, List.of());
  }
}
```

**Spring:**
```java
@RestController
@RequestMapping("/search/trips")
public class SuggestionsController {
  @Autowired TripService service;

  @GetMapping
  @SpringBehaviourExecution(execution =
    @BehaviourExecution(model = Trip.class, layer = Layer.CONTROLLER, action = Action.LIST)
  )
  public Page<Trip> suggest(@RequestParam String location) {
    List<SearchTerm> search = List.of(
      SearchTerm.builder().field("origin").op(SearchOperation.like).value(location).build()
    );
    return service.list(1, 10, search, List.of());
  }
}
```

This ensures any behaviours registered for `Trip` / `CONTROLLER` / `LIST` fire around your custom method, just as they would for the generated endpoint.

## Controller Extensions

Use `@Apized.Extension(layer = Layer.CONTROLLER)` to override a generated action. The extension must be a concrete bean (`@Singleton` in Micronaut or `@Component` in Spring); the generated controller injects and delegates to it:

```java
@Singleton   // @Component for Spring
@Apized.Extension(layer = Layer.CONTROLLER)
public class RouteControllerExtension {
  @Inject RouteService routeService;

  @Apized.Extension.Action(Action.DELETE)
  public Route delete(UUID id) {
    Route route = routeService.get(id);
    route.setDeleted(true);
    return routeService.update(id, route);
  }
}
```

Reference it via `@Apized(extensions = RouteControllerExtension.class)`. The framework calls your method instead of the generated DELETE.

## Custom Controllers

For operations that don't fit CRUD (e.g. login, password reset, token exchange), write a fully custom controller and inject the generated services.

### Custom Controller Preflight

Before shipping a custom controller, check:

- **Responses:** For Micronaut compile-time-serde DTOs, use the project's Micronaut Serde convention (typically `@Serdeable`; add explicit introspection only when required by the project or version). For Spring, use the application's Jackson/Spring MVC DTO configuration. Compilation alone does not prove either engine can encode the HTTP response.
- **Tests:** Exercise the real HTTP response encoding and assert the response body for each custom route, including nested DTOs and paginated (`Page<T>`) content.
- **State changes:** Use generated services for model mutations. If the route implements an Apized action, apply `@MicronautBehaviourExecution` or `@SpringBehaviourExecution` explicitly so the required controller-layer behavior pipeline runs; service calls then run service-layer behaviors. Do not write directly through repositories to bypass these pipelines.
- **Exposure and access:** Restrict `@Apized(operations = ...)` to only the CRUD actions that are intended to be public. Give custom routes an explicit, fail-closed access policy—deny unless the caller has the required permission—and never rely on the development `MemoryUserResolver` in production.

**Micronaut:**
```java
@Controller("/users/{username}/password")
@ExecuteOn(TaskExecutors.BLOCKING)   // required for any blocking I/O (JPA, JDBC)
public class PasswordResetController {
  @Inject UserRepository userRepository;
  @Inject UserService userService;

  @Delete
  @Status(HttpStatus.ACCEPTED)
  public void requestReset(String username) {
    userRepository.findByUsername(username).ifPresent(user -> {
      user.setResetCode(CodeGenerator.generate());
      userService.update(user.getId(), user);
    });
  }

  @Post
  public void resetPassword(String username, @Body ResetRequest body) {
    User user = userRepository.findByUsername(username).orElseThrow(NotFoundException::new);
    if (!user.getResetCode().equals(body.code())) throw new UnauthorizedException();
    user.setPassword(body.newPassword());
    userService.update(user.getId(), user);
  }
}
```

**Spring:**
```java
@RestController
@RequestMapping("/users/{username}/password")
public class PasswordResetController {
  @Autowired UserRepository userRepository;
  @Autowired UserService userService;

  @DeleteMapping
  @ResponseStatus(HttpStatus.ACCEPTED)
  public void requestReset(@PathVariable String username) {
    userRepository.findByUsername(username).ifPresent(user -> {
      user.setResetCode(CodeGenerator.generate());
      userService.update(user.getId(), user);
    });
  }

  @PostMapping
  public void resetPassword(@PathVariable String username, @RequestBody ResetRequest body) {
    User user = userRepository.findByUsername(username).orElseThrow(NotFoundException::new);
    if (!user.getResetCode().equals(body.code())) throw new UnauthorizedException();
    user.setPassword(body.newPassword());
    userService.update(user.getId(), user);
  }
}
```

Custom controllers have full access to `ApizedContext`, all generated services, and repository extensions.

## Complete Example

### Parent model (top-level)

```java
@Entity
@Getter @Setter
@Apized(
  operations = {Action.LIST, Action.GET, Action.CREATE, Action.UPDATE, Action.DELETE},
  audit = true,
  event = true
)
public class Organization extends BaseModel {
  @NotBlank
  private String name;

  @OneToMany(mappedBy = "organization", orphanRemoval = true)
  private List<Department> departments;
}
```

### Child model (scoped under Organization)

```java
@Entity
@Getter @Setter
@Apized(
  scope = Organization.class,
  operations = {Action.LIST, Action.GET, Action.CREATE, Action.UPDATE, Action.DELETE}
)
public class Department extends BaseModel {
  @NotBlank
  private String name;

  @ManyToOne
  private Organization organization;

  @ManyToOne
  private Employee manager;
}
```

This generates endpoints like `GET /organizations/{organizationId}/departments/{id}`.

### Behaviour on the child

```java
@Singleton   // @Component for Spring
@Behaviour(
  model = Department.class,
  layer = Layer.SERVICE,
  when = When.BEFORE,
  actions = Action.CREATE
)
public class DepartmentCreationBehaviour implements BehaviourHandler<Department> {
  @Override
  public void preCreate(Execution<Department> execution, Department input) {
    // e.g. default the manager to the current user
    UUID currentUser = ApizedContext.getSecurity().getUser().getId();
    if (input.getManager() == null) {
      Employee mgr = new Employee();
      mgr.setId(currentUser);
      input.setManager(mgr);
      input._getModelMetadata().getTouched().add("manager");
    }
  }
}
```

### Custom repository query

```java
@Apized.Extension(layer = Layer.REPOSITORY)
public interface DepartmentRepositoryExtension {
  Page<Department> findByOrganizationAndManagerId(UUID organizationId, UUID managerId, Pageable pageable);
}
```

Reference it via `@Apized(extensions = DepartmentRepositoryExtension.class)` on the model.

---
