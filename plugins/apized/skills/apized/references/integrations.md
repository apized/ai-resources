# Apized Integrations

## Federation (cross-API references)

Apized supports nested-read federation/model expansion: a requested federated relationship is resolved and inlined during model drilling. It is not a general API gateway or write-federation facility.

**Important:** The root object of any query must be requested from the server that owns that model directly. Federation only resolves nested references.

### Declaring a federated field

```java
@Getter @Setter @NoArgsConstructor
@Serdeable
@Federated
public class CatalogItem implements Model {
  private UUID id;
  private UUID catalogItemId;
}

@Entity
@Getter @Setter
@Apized
public class Order extends BaseModel {
  // 'catalog' is the federation alias; CatalogItem is the remote type.
  // URI placeholders are resolved from properties on the CatalogItem value.
  @Federation(value = "catalog", type = "CatalogItem", uri = "/items/{catalogItemId}")
  private CatalogItem catalogItem;
}
```

A federated **reference type** must be a `Model` and use `@Federated` (plus framework serialization annotations such as `@Serdeable` in Micronaut). It is not an `@Entity`/`@Apized` local resource. Scalar UUID references are a separate supported source-level pattern described below.

When a client requests `?fields=catalogItem.name`, apized calls the remote catalog service to resolve `CatalogItem` and inlines the result.

Federation currently resolves reads only. A local generated `POST`/`PUT`/`DELETE` does not forward a federated field's mutations to the remote service; send those requests to the owning service instead.

### Scalar owner federation

**Security prerequisite:** In the inspected 2.0.6 Micronaut path, nested client-selected fields are forwarded to the remote service using configured federation credentials, and its response is parsed as a generic map. A minimal local federated DTO does not whitelist remote response fields. The inspected `BaseModel` already annotates inherited `createdBy` and `lastUpdatedBy` UUIDs for auth federation, so audit those inherited fields as well; their actual exposure depends on the target serializer, selected fields and policy. The downstream auth service may protect sensitive data: verify its actual authorization and projection using the exact federation credentials and distinct callers before enabling expansion. Test sensitive field selections and wildcard/nested requests with least-privilege callers and inspect actual responses and outbound requests; do not assume either exposure or protection without that evidence.

The inspected Micronaut serialization and resolver source supports a scalar UUID target, as demonstrated by `BaseModel.createdBy`. Only after the security prerequisite is met, a model can combine a persisted scalar owner and a federated read without introducing a local user entity:

```java
@JsonProperty(access = JsonProperty.Access.READ_ONLY)
@Owner(actions = {Action.GET}) // configure only the accepted ownership actions
@Federation(value = "auth", type = "User", uri = "/auth/users/{id}")
private UUID ownerId;
```

In the inspected 2.0.6 source, `?fields=ownerId.name` invokes the remote resolver, which maps a scalar target to `{id}` and appends the requested fields; without subfields the target remains a UUID. The owner permission enricher separately reads the stored UUID. `@JsonIgnore` suppresses serialization and thus expansion; `READ_ONLY` is intended to expose the value without accepting input. A consumer team reports a passing Micronaut HTTP test against mock auth: nested owner expansion used the correct UUID and service bearer, and forged create owners were ignored with persisted values verified. This is reported mock evidence, not an independently reproduced result or proof of real auth protection, deployment routing, update protection or outage behavior. Test the actual version, generated serializer, GET/LIST response shape, persisted owner and create/update spoof attempts, including privileged users.

Configure the `auth` federation alias with a base URL such that `baseUrl + uri` produces the actual remote path exactly once. The resolver uses configured headers or a service-token fallback, not necessarily the caller's identity; enforce least privilege, assess remote field authorization, and test with distinct callers. In the inspected source, remote errors are logged and resolution falls back to the original target; it does not check HTTP status before parsing. Exercise missing configuration, denied/malformed/failed upstream responses, timeouts, sensitive logs and fallback behavior; do not assume fail-closed expansion or successful federation from an HTTP 200 on the local endpoint.

### Configuration

```yaml
# application.yml
apized:
  federation:
    catalog:                               # alias used in @Federation(value = ...)
      baseUrl: https://catalog-api.example.com
      headers:                             # optional; if Authorization absent, falls back to global apized.token
        Authorization: "Bearer ${CATALOG_TOKEN}"
      queryParams:                         # optional extra query params appended to every federation call
        - "version=2"
```

### FederationContext

The `FederationContext` maintains a per-request cache of already-fetched federated models to avoid duplicate remote calls:

```java
ApizedContext.getFederation()  // access cache and federation config inside behaviours
```

## Audit & Events

- **Audit**: Every CREATE/UPDATE/DELETE is recorded automatically when `audit = true`. Pass `X-Reason` header to attach a reason.
- **Events**: Published on CREATE/UPDATE/DELETE when `event = true`. Format: `{slug}.{entityType}.{action}d` (e.g., `myapp.product.created`).

Event delivery requires a messaging adapter. For RabbitMQ, add `micronaut-messaging-rabbitmq` (or `spring-messaging-rabbitmq`) and configure:

```yaml
rabbitmq:
  exchange: apized   # topic exchange name (default: "apized"); routing key = event type
  # standard rabbitmq connection properties (uri, host, port, etc.)
```

`ApizedStartupEvent` is fired by the framework after initialization. Use it to bootstrap data (e.g. ensure default roles/users exist):

```java
// Micronaut
@EventListener
void onStartup(ApizedStartupEvent event) { ensureDefaults(); }

// Spring
@EventListener
void onStartup(ApizedStartupEvent event) { ensureDefaults(); }
```

You can inject custom headers into all outgoing event messages for the current request:

```java
// adds to AMQP message headers alongside timestamp, token, and path variables
ApizedContext.getEvent().getHeaders().put("tenantId", tenantId.toString());
```

You can also publish custom events manually from a behaviour — they are queued in the request scope and delivered only if the request succeeds:

```java
ApizedContext.getEvent().add(new Event(
  ApizedContext.getRequest().getId(),  // correlationId
  "notification.email.order-complete", // event type / routing key
  Map.of("orderId", order.getId(), "userId", order.getOwner())  // payload
));
```

Use `@AuditIgnore` / `@EventIgnore` to exclude a field from the snapshot, and `@AuditField` / `@EventField` to include a computed/virtual value (can be placed on a method):

```java
public class Order extends BaseModel {
  private BigDecimal unitPrice;
  private Integer quantity;

  @AuditIgnore   // never appears in audit snapshots
  @EventIgnore   // never appears in event payloads
  private String internalNote;

  @AuditField    // included in audit snapshot even though it's not a persisted column
  @EventField
  public BigDecimal getTotal() {
    return unitPrice.multiply(BigDecimal.valueOf(quantity));
  }
}
```

For relationships, use `@EventField({"id", "name"})` to restrict which sub-fields appear in the event payload (avoids large nested payloads):

```java
@EventField({"id", "name"})   // only id and name of each role are included in events
@ManyToMany
private List<Role> roles;
```

## Tracing Module (`micronaut-tracing` / `spring-tracing`)

Apply `@Traced` to a method (or a class in Micronaut) to create an OpenTelemetry span automatically:

```java
// Simple usage — span name defaults to "ClassName::methodName"
@Traced
public void processOrder(UUID orderId) { ... }

// Custom name + kind + attributes referencing method parameters
@Traced(
  value = "payment.charge",
  kind = TraceKind.CLIENT,
  attributes = {
    @Traced.Attribute(key = "order.id", arg = "orderId"),
    @Traced.Attribute(key = "gateway", value = "stripe")
  }
)
public void chargeCard(UUID orderId, BigDecimal amount) { ... }
```

`TraceKind` values: `INTERNAL` (default), `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER`.

### Micronaut Logback and OpenTelemetry logs

For the inspected Apized 2.0.6 Micronaut module, opt in to `org.apized:micronaut-tracing` and ensure `ch.qos.logback:logback-classic` is on the runtime classpath. The tracing module declares Logback compile-only; use the application's existing Micronaut/platform-managed version where available, and inspect the resolved runtime graph. The Apized BOM manages Apized modules, not third-party Logback. Match the tracing module to the chosen framework version and verify its published artifact.

A minimal `src/main/resources/logback.xml` attaches both console and Apized's appender (adapt the existing logging configuration rather than replacing it blindly):

```xml
<configuration>
  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder><pattern>%d{HH:mm:ss.SSS} %-5level %logger{36} trace_id=%X{trace_id} span_id=%X{span_id} - %msg%n</pattern></encoder>
  </appender>
  <appender name="OTEL" class="org.apized.micronaut.tracing.OpenTelemetryAppender"/>
  <root level="INFO">
    <appender-ref ref="CONSOLE"/>
    <appender-ref ref="OTEL"/>
  </root>
</configuration>
```

The console pattern reads trace and span IDs from MDC; it does not populate them. Verify the target runtime's OpenTelemetry/MDC integration and correlation within an active request; IDs may be empty without it.

In the inspected version, `LoggingConfiguration` activates when `micronaut.otel.enabled=true` and installs the log SDK on server startup; it reads `micronaut.application.name`, `otel.exporter.otlp.endpoint`, `otel.exporter.otlp.key` and `otel.exporter.otlp.instance`, using a gRPC exporter with an `api-key` header. Supply deployment-specific configuration and secrets externally, verify the collector protocol and the selected version's requirements, and avoid assuming log export and tracing share initialization. Startup logging may precede SDK installation.

**Before real credentials:** an auth client may place bearer tokens in URL paths, and the inspected Micronaut `SecurityFilter` logs resolver exceptions including messages and stack traces. Check and redact application and proxy/access logs, OpenTelemetry logs and traces end-to-end; do not emit secrets or full sensitive URLs. With synthetic non-secret markers, verify Logback loads both appenders and console output, then verify the collector actually receives the intended records without credentials. A loaded appender or successful startup alone does not prove export.

Requires a `Tracer` bean in the context (e.g. via the OpenTelemetry SDK). If no `Tracer` bean is present the interceptor is inactive.

---

## Distributed Lock Module (`micronaut-distributed-lock` / `spring-distributed-lock`)

Inject `LockFactory` to run code under a named distributed lock (backed by ShedLock over JDBC). Use `@Inject` (Micronaut) or `@Autowired` (Spring).

```java
@Inject LockFactory lockFactory;  // or @Autowired for Spring

// Basic — acquire lock, run task
lockFactory.executeWithLock("generate-invoices", () -> {
  invoiceService.generateMonthly();
});

// With retry — keep trying to acquire lock for up to 30 seconds
lockFactory.executeWithLockRetry("send-notifications", Duration.ofSeconds(30), () -> {
  notificationService.sendPending();
});

// Full control — lock held at least 5s, at most 10min, with retry
lockFactory.executeWithLock("sync-catalog", true, Duration.ofSeconds(5), Duration.ofMinutes(10), () -> {
  catalogService.sync();
});
```

Requires a `shedlock` table in the database (created by your Flyway/Liquibase migration).

---

## MCP Integration (`micronaut-mcp` / `spring-mcp`)

When `mcp = true` (the default) and the MCP module is on the classpath, the annotation processor generates a `{Type}McpTools` bean that exposes each enabled CRUD operation as an MCP tool callable by AI agents.

### Generated tools

For a model `Product` with all five operations enabled, the following MCP tools are registered:

| Tool name | Operation |
|---|---|
| `product_list` | LIST — with `page`, `pageSize`, `search`, `sort`, `fields` params |
| `product_get` | GET — with `id`, `fields` params |
| `product_create` | CREATE — with `it` (the model object), `fields` params |
| `product_update` | UPDATE — with `id`, `it`, `fields` params |
| `product_delete` | DELETE — with `id` param |

Tool names are `{snake_case_type}_{action}`. For `ApiKey`, enabled LIST/GET/CREATE/DELETE operations generate `api_key_list`, `api_key_get`, `api_key_create`, and `api_key_delete`. Only operations declared in `@Apized(operations = ...)` are generated. Generated MCP CRUD invokes the same controller/service behaviour pipelines as generated HTTP CRUD; test the generated tool rather than assuming behaviours are bypassed.

### Authentication

The `McpContextInitializer` bean (provided by the MCP module) re-initialises the apized security context from the `Authorization: Bearer <token>` header of the incoming MCP request, delegating to the registered `UserResolver`. It is only active when a `UserResolver` bean is present.

### Custom HTTP endpoints need explicit MCP tools

`mcp = true` generates tools **only** for enabled model CRUD actions. A custom controller route—such as `POST` or `DELETE /users/{uuid}/permissions/{permission}`—is an HTTP endpoint and is **not** automatically registered as an MCP tool.

Delegate custom tools to the same generated service or domain logic used by the endpoint; do not write directly to a repository.

**Micronaut** uses Micronaut MCP's `@Tool` and `@ToolArg` in a dedicated `@Singleton` adapter:

```java
import io.micronaut.context.annotation.Singleton;
import io.micronaut.mcp.annotations.Tool;
import io.micronaut.mcp.annotations.ToolArg;

@Singleton
public class UserPermissionMcpTools {
  private final UserService userService;

  public UserPermissionMcpTools(UserService userService) {
    this.userService = userService;
  }

  @Tool(name = "user_add_permission", description = "Grant a permission to a user")
  public User addPermission(
      @ToolArg(name = "userId") UUID userId,
      @ToolArg(name = "permission") String permission) {
    return userService.addPermission(userId, permission);
  }
}
```

**Spring** uses Spring AI's `@Tool` and `@ToolParam` in a `@Component` adapter:

```java
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

@Component
public class UserPermissionMcpTools {
  private final UserService userService;

  public UserPermissionMcpTools(UserService userService) {
    this.userService = userService;
  }

  @Tool(name = "user_add_permission", description = "Grant a permission to a user")
  public User addPermission(
      @ToolParam(description = "User UUID") UUID userId,
      @ToolParam(description = "Permission to grant") String permission) {
    return userService.addPermission(userId, permission);
  }
}
```

Generated MCP tools initialize `ApizedContext` themselves. A hand-written tool that calls Apized services directly must initialize it with `McpContextInitializer.init()`. Ensure the MCP transport supplies a Bearer token and verify authorization with an integration test: initialization without an `Authorization` header does not populate the Apized user. Generated MCP tools catch exceptions and return `"Error: ..."` strings, so MCP clients and tests must treat that result as a failure rather than a successful domain payload. Choose stable, descriptive tool names and validate tool arguments just as you would validate HTTP input.

For security-sensitive CRUD, validate MCP separately from HTTP:

- create with an authorized bearer token and assert a valid payload rather than an `Error:` string;
- verify the one-time secret is present only in the create result, then absent from GET/LIST results and error text;
- reject missing, malformed, foreign-owner, and revoked credentials; and
- verify disabled operations (for example `api_key_update`) are not registered.

### Disabling MCP for a specific model

```java
@Apized(mcp = false)
public class InternalModel extends BaseModel { ... }
```
