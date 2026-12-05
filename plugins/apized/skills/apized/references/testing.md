# Apized Testing

### Verified application example: auth Role (Micronaut 2.0.3)

This is a **runnable existing application**, not a standalone copy-and-paste skeleton. Use the complete [auth repository](https://github.com/apized/auth) at its pinned version and its existing runner, resolver fixtures, application configuration and migrations. The following extracts illustrate the model-to-schema-to-feature path; the omitted Role relationships and schema are required by the actual application. Do not copy the SQL excerpt as a replacement for its complete migration.

```java
// server/src/main/java/org/apized/auth/api/role/Role.java (extract)
@Getter @Setter @Entity @Serdeable @NoArgsConstructor
@Apized(extensions = {RoleRepositoryExtension.class})
public class Role extends BaseModel {
  @NotBlank protected String name;
  protected String description;
  // See source for permissions and users mappings.
}
```

```sql
-- server/src/main/resources/db/migration/V0.0.1__Create_db.sql (role table extract)
create table role (
  id uuid not null primary key,
  created_at timestamp, created_by uuid,
  last_updated_at timestamp, last_updated_by uuid,
  version bigint not null, metadata jsonb default '{}',
  name varchar(255), description varchar(1024), permissions jsonb default '[]'
);
```

```gherkin
# server/src/test/resources/features/role/get.feature
Feature: Get roles
  Background:
    Given there is a role role with
      | name | test role |
  Scenario: Anonymous can't get roles
    Given I login as anonymous
    When I get a role with id ${role.id}
    Then the request fails
    And the response path "errors" contains element with
      | message | (auth.role.get.${role.id}) Not allowed to get Role with id ${role.id} |
  Scenario: Admin can get roles
    Given I login as administrator
    When I get a role with id ${role.id}
    Then the request succeeds
    And the response contains
      | name | test role |
```

From the auth repository root, with Docker available, run:

```sh
CUCUMBER_FEATURES=src/test/resources/features/role/get.feature ./gradlew :server:cleanTest :server:test --tests org.apized.auth.integration.IntegrationTests --no-daemon
```

Observed on auth `apizedVersion=2.0.3`: **2 scenarios, 0 failures**, PostgreSQL Testcontainers; Gradle reported BUILD SUCCESSFUL. The run used JDK 25 and emitted JaCoCo 0.8.12 unsupported-class-version instrumentation warnings; use the application's JDK 21 toolchain for clean coverage. The background creates a persisted fixture and the authorized GET returns it; the test's `anonymous` login asserts a permission error but does **not** establish that the HTTP request was credential-free. Preserve this excerpt as upstream evidence, not as the recommended anonymous test: additionally exercise a fresh request without credentials as described below. Role is global; this example does not establish an ownership policy. Run `role/create.feature` as well for explicit public create coverage. These extracts are not independently validated as a new standalone project.

## Ownership and LIST regression checks

For each target release, inspect generated sources and resolved artifacts, then use a disposable production-family database. Test an authenticated HTTP create with a forged owner ID and assert the stored owner through an independent database-backed read, not only the response. Cover omitted, null, and supplied owner values and unprivileged versus privileged callers; assert the intended denial or server-derived result rather than assuming either. Trace the assigning component separately from the observed outcome.

For membership policies, exercise owner, non-owner member, outsider and global identities with overlapping and unrelated rows. Assert exact content and totals across multiple pages, including boundary cases: filtering after pagination is insufficient. An older Vivi consumer's journey scenarios specify three users' records, with an administrator seeing all three and each regular user seeing only their own; this illustrates an isolation test, not a universal policy or a verified current test run. Include null-owner cases when the schema permits them. Verify direct GET and LIST independently, including denial, search/sort restrictions, and any alternate service or repository overloads. Use a non-default configured slug. In a reversible experiment remove only the suspected redundant component, run focused HTTP tests and inspect persisted state; restore it if unsupported, then run the full suite. Do not change migrations already applied to shared or reused databases.

## Test Module (`micronaut-test` / `spring-test`)

Use the Apized test module for HTTP-level Cucumber integration tests. It boots the real application, discovers generated model services, sends requests with REST Assured, understands `@Apized(scope = ...)` hierarchies, and resets the database and registered service mocks before each scenario. Prefer a real disposable database over repository mocks.

### Test language and framework conventions

Follow the target project's established test language and framework. In inspected Apized projects the integration runner, test-only controllers, resolver fixtures, service mocks and custom Cucumber steps are Groovy under `src/test/groovy`; scenarios are Gherkin `.feature` files. This is a strong project convention, **not** a technical requirement that all Apized tests must be Groovy. Auth 2.0.3's Groovy `IntegrationTests` is a Cucumber runner, not a Spock specification; its `AuthSteps` and `UserResolverMock` are Groovy glue/fixtures. The framework's Micronaut and Spring `ServiceSpec`, and the older PostgreSQL sample's `ServiceSpec`, extend Spock `Specification` and mock repositories for focused service unit tests. Use Groovy/Spock for unit and suitable supplementary tests where the target project does so; use Cucumber for the HTTP integration scenarios. These are complementary frameworks, not interchangeable runners. Java/JUnit is appropriate when already established in the target project or needed for a focused supplemental test; preserve its discovery configuration.

### Recommended test layout

```text
src/test/groovy/com/yourcompany/integration/
  IntegrationTests.groovy
  TestController.groovy                 # only when tests need internal state
  mocks/TestUserResolver.groovy
  mocks/ExternalClientMock.groovy
  steps/ProductSteps.groovy             # only domain-specific language
src/test/resources/
  application-test.yml
  cucumber.properties                   # optional IDE/CLI defaults
  features/product/                      # one file per exposed action
    list.feature
    get.feature
    create.feature
    update.feature
    delete.feature
    activate.feature                    # example custom operation, if exposed
  payloads/...                           # optional request/response fixtures
```

**Built-in steps first:** Before adding project glue, inspect the installed Apized test module's registered steps and compare similar [apized-auth features](https://github.com/apized/auth/tree/main/server/src/test/resources/features). Use built-in steps for supported fixture setup, generated CRUD, login, response fields, collections and validation errors. Do not add resource-specific wrappers that merely rename these operations or duplicate their assertions.

Add a narrow, reusable custom step only for a demonstrated gap in the installed version, such as an unsupported query operation or a credential-free request that existing helpers cannot safely express. Record custom responses in the shared integration context where appropriate so built-in assertions inspect the current response. Preserve exact HTTP status checks with a minimal assertion or focused supplemental test if built-in steps cannot express them; generic success/failure is not equivalent. A token for an `anonymous` fixture is not a credential-free request.

Before handoff, review each custom step and state what the installed framework cannot already do; remove redundant steps and run the affected features.

### Organize features and plan coverage by action

Prefer one resource directory and one focused feature per exposed action, as in [apized-auth's role features](https://github.com/apized/auth/tree/main/server/src/test/resources/features/role): `list.feature`, `get.feature`, `create.feature`, `update.feature`, and `delete.feature`. Give custom operations separate focused features and omit unexposed actions. This is a recommended organization, not a framework requirement. Do not collapse CRUD into one short feature merely because the endpoints are generated. Auth is a structural reference, not a complete coverage specification: its `login as anonymous` and generic failure assertions do not prove a credential-free request or an exact status.

Before writing scenarios, inspect each resource's model, Bean Validation and database constraints, behaviors, actual permissions, relationships, and applicable requirements. For **each exposed action**, record expected outcomes for relevant personas and cases, expected status and observable state, plus not-applicable cases and unresolved requirements. Use this matrix to drive each feature; do not invent ownership or other policy to fill cells.

| Action | Cases to consider where applicable |
| --- | --- |
| LIST | Each persona's allowed/denied access; empty and populated results; filtering, sorting, pagination and totals. |
| GET | Each persona's access; existing, missing and deleted resources; important returned values. |
| CREATE | Each persona's access; required/missing/null, invalid and boundary inputs and valid alternatives; database constraints; returned values and a read-back when testing persistence. |
| UPDATE | Each persona's access; changed fields and preserved untouched fields; valid alternatives and invalid/missing/null/boundary inputs; read back to prove rejected updates left persisted data unchanged. |
| DELETE | Authorized and forbidden deletion; subsequent observable state and applicable dependency or relationship effects. |
| Custom | Actual operation's access, input constraints, persisted effects and observable side effects. |

Use scenario outlines for validation matrices, asserting structured error fields and messages as well as status. Cover ownership, inferred permissions, relationship changes, behaviors, events and other side effects only if implemented or required. For a global resource test its real permission policy and mark ownership-specific scenarios not applicable. Apply the [persona guidance](#authentication-fixture-and-access-personas) to every relevant action.

**One behavior and one action under test per scenario:** Use `Given` for required state and identity, `When` for the action being tested, and `Then` for its observable outcomes. Gherkin allows `And` (or `But`) after `Given`, `When`, or `Then` to continue that stage; use it judiciously for clarity, not to conceal unrelated actions or test multiple behaviors. Split multiple operations, query variants, or lifecycle stages into focused, independently runnable scenarios. Use a `Background` only for genuinely shared preconditions, and a `Scenario Outline` when the action and assertions differ only in inputs and expected results. A setup operation may establish a genuine precondition (for example, a previously deleted record when testing retrieval), but must not be a second behavior under test; merely relabeling extra actions as `Given` or `And` does not satisfy this rule.

Preserve persistence and denied-mutation coverage through appropriate independent tests or observable assertions, including authorized read-back where needed. Use built-in Apized steps whenever supported. After restructuring, run each affected feature and the full suite.

**Meaningful assertions:** distinguish the status expected by the actual contract, such as `400`, `403`, or `404`; `the request fails` alone cannot distinguish them. Use installed framework steps where they express the assertion; when exact status or another necessary assertion is unavailable, add a small focused test-only assertion step or HTTP helper instead of weakening the test. Assert both the exact status and relevant response body. Verify step expressions against the installed Apized version before use. After a denied mutation, read the resource as an authorized persona and verify its persisted state is unchanged.

Test omitted properties and explicit JSON `null` separately where relevant, especially for primitive model fields: deserialization can fail differently from Bean Validation. If invalid input produces a server error, report a defect or coverage gap; do not make that error the expected contract merely to pass the suite.

Each scenario must be self-contained or use a clear `Background`, never data or execution order from another scenario. Use the engine-matched Apized Cucumber module, the project's supported runner, and a real disposable production-family database; do not mock repositories or generated services. Run each action feature independently and then the full integration suite; verify report names and scenario counts, and avoid Gradle up-to-date results masking changed feature selectors. Record coverage gaps and cases blocked by unresolved requirements or authentication integration. Generated CRUD tests prove only the behavior actually exercised—not broader product functionality, production authentication, or an unimplemented authorization policy.

**Final feature review — shared setup:** deliberately compare preconditions across all scenarios and move genuinely shared setup, such as a common admin login or fixture creation, into a short, readable Gherkin `Background`. It runs before every scenario and every Scenario Outline example, so include only preconditions appropriate to all of them. Keep persona switches and scenario-specific setup in the scenarios; do not seed a resource when a scenario needs an empty collection or tests behavior before that resource exists. Preserve meaningful checks that fixture creation succeeded and never introduce dependencies between scenarios. After refactoring, run the affected features and verify scenario isolation and assertions still hold.

### Engine test-server baseline (verify against your version)

The current framework source supplies `MicronautTestServer` and `SpringBootTestServer`; they are starting points, not a universal runner prescription. The auth application pinned to 2.0.3 instead uses its own `@MicronautTest` + JUnit 4 Cucumber runner without extending either class; its setup works with its particular dependencies and glue. Older samples use Apized 0.2.4 and a similar runner, so do not transplant their dependency or step assumptions to 2.x. Inspect the installed test module and a passing runner in the target application first.

Where supported by the installed version, select the matching engine base:

```groovy
// Micronaut
@CucumberOptions(glue = ['org.apized', 'com.yourcompany'])
class IntegrationTests extends MicronautTestServer { }

// Spring
@CucumberOptions(glue = ['org.apized', 'com.yourcompany'])
class IntegrationTests extends SpringBootTestServer { }
```

`org.apized` in `glue` discovers the built-in steps and lifecycle hooks. Add the application's package for custom steps. For Spring, set `SPRING_MAIN_CLASS` to the fully-qualified application class because `SpringBootTestServer` uses it to boot Spring.

### Project-specific runner recipe

Java versions, Gradle versions, JUnit Vintage, `@MicronautTest`, and test annotation processors depend on the application's tested toolchain; they are not universal Apized framework requirements. If a project uses a JUnit 4 `@RunWith(Cucumber.class)` runner, retain JUnit Vintage as required by that project's dependency graph. Record the exact configuration as a reproducible project recipe rather than presenting it as framework-wide guidance.

For Micronaut, use the test bootstrap established by your application/version; do not combine incompatible bootstraps blindly. Concrete Java test beans—including resolvers, controllers, mocks, and behaviours—need a Micronaut bean annotation such as `@Singleton` or `@Controller` **and** generated bean metadata. Ensure the Java test annotation processor is present; add it only if the existing build does not already supply it:

```gradle
dependencies {
  testAnnotationProcessor "io.micronaut:micronaut-inject-java"
}
```

Use the engine-matched Apized test module, but check the resolved `testImplementation` dependencies before declaring it: the inspected 2.0.4-SNAPSHOT development plugin adds it automatically. For other releases, verify the plugin; if it is absent, declare the matching module with a version or platform constraint appropriate to that release. See [Gradle setup](../SKILL.md#gradle-setup-consumer-project) for version and BOM release caveats. The example above is a project-specific processor setup, not proof that the development BOM resolves or executes this third-party processor.

Replace the **concrete** production resolver class (for example, `SharedAuthUserResolver.class` or `DBUserResolver.class`), never `UserResolver.class`:

```java
import io.micronaut.context.annotation.Replaces;
import jakarta.inject.Singleton;

@Singleton
@Replaces(SharedAuthUserResolver.class) // or DBUserResolver.class in this application
public class TestUserResolver extends AbstractMicronautUserResolverMock {
  // Provide the test users required by this module's features.
}
```

If Java test-bean discovery or replacement remains problematic, try test-only beans in `src/test/groovy` using the project's configured Groovy/Micronaut processors; this fallback is observed in auth, not a guarantee without the matching build configuration. Keep feature discovery scoped to the module's own `src/test/resources/features` directory so it cannot execute another module's feature files. Cucumber's `features` option, `cucumber.features` property and `CUCUMBER_FEATURES` environment variable can override one another; check the effective configuration and test report scenario names/count. Gradle can mark a test up-to-date even after an environment-only feature selection changes: use `cleanTest` or configure that selector as an input before claiming the newly selected scenarios ran. Glue must include both `org.apized` and any application packages containing custom steps; overly broad overlapping glue can cause duplicate or ambiguous steps.

When a scenario needs to inspect test state, expose only opaque test support through a test-only controller. Extend `MicronautTestController` and use the `/integration` prefix: built-in login and reset support also requires that prefix.

```java
import io.micronaut.http.annotation.Controller;
import io.micronaut.http.annotation.Get;

@Controller("/integration")
public class IntegrationTestController extends MicronautTestController {
  @Get("/reset-state")
  public void resetOpaqueState() {
    reset();
  }

  @Get("/verification-state")
  public Object readOpaqueVerificationState() {
    return verificationState();
  }
}
```

Keep these endpoints minimal and test-only: return opaque reset or verification data rather than exposing domain internals. Use the concrete reset and verification accessors supplied by the module version in use when their names differ.

| Symptom | Check |
| --- | --- |
| Cucumber runner or built-in steps are missing | Include `org.apized` plus the application package in `glue`; use the runner supported by the project's Cucumber setup. A JUnit 4 `@RunWith(Cucumber.class)` setup also needs JUnit Vintage. |
| Java replacement is ignored or unavailable | Check the version's test bootstrap; add `testAnnotationProcessor "io.micronaut:micronaut-inject-java"`; annotate every concrete Java test bean with `@Singleton`/`@Controller`; replace `SharedAuthUserResolver.class` or `DBUserResolver.class`, never `UserResolver.class`. If discovery is still unreliable, move test-only beans to `src/test/groovy`. |
| `/integration` endpoints return 404 | Keep the test controller in the test source set, annotate it with `@Controller("/integration")`, and extend `MicronautTestController`. |
| Features from another module run or local features are not found | Scope feature discovery to this module's `src/test/resources/features` directory. |
| Gradle or Java startup/processor failures | Use the Java and Gradle versions verified by the application; capture the working versions in that project's test recipe. |

Optional `src/test/resources/cucumber.properties` for IDE/CLI discovery:

```properties
cucumber.glue=org.apized,com.yourcompany
cucumber.plugin=pretty
```

Run all tests with `./gradlew test` (or `./gradlew :server:test` in a multi-project build). To support CI/test partitioning, a project can pass exclusions into Gradle and map them to `test.exclude(...)`, for example with `-PexcludeTests=...`.

### Docker/Testcontainers daemon compatibility

If Testcontainers fails because the Docker daemon requires a newer API version than the test JVM negotiates, set the API version on the Gradle test executor:

```gradle
tasks.withType(Test).configureEach {
  systemProperty("api.version", "1.40")
}
```

Use the value required by the target Docker/Testcontainers environment; `1.40` is a known compatibility setting, not a universal framework default.

### Test profile and real database

Use the `test` profile and a random port. For Micronaut with PostgreSQL Testcontainers JDBC:

```yaml
# src/test/resources/application-test.yml
datasources:
  default:
    url: jdbc:tc:postgresql:16:///app
    driverClassName: org.testcontainers.jdbc.ContainerDatabaseDriver
    username: test
    password: test

micronaut:
  server:
    port: 0

endpoints:
  all:
    port: 0
    enabled: false
```

Use the same database family as production so migrations, constraints, native column types, and queries are exercised. The framework test controller truncates non-Flyway tables between scenarios for H2, MySQL, PostgreSQL, Oracle, and SQL Server, then re-runs startup initialization. Do not depend on records created by another scenario; put shared setup in `Background` or startup fixtures.

### Flyway migration safety

Never edit a versioned migration already applied to a shared or reused database, including a reused Testcontainers database. Flyway records its checksum; even simplifying a newly added migration after a local run can cause validation to block application startup and **all** tests. Add a follow-on migration to remove/alter columns or constraints instead. Scenario truncation does not remove Flyway history. Recreate a database only when it is confirmed disposable and owned by the test run; do not repair shared migration history to hide a mismatch.

### Authentication fixture and access personas

Name personas for their domain role, not generic labels such as `writer`, `reader`, or `denied`. Use `admin`, `owner`, and `other` only where those concepts describe the actual policy. Give every authenticated persona a distinct ID and credentials and explicitly assign the permissions needed for the case; avoid `*` on owner/other because it masks ownership checks. Assert each persona's expected status and relevant response/error or persisted effect, based on the actual policy—not merely that requests differ.

- **Owned resource:** only if the resource actually implements ownership (for example via `@Owner` or explicit policy), create a resource belonging to `owner`. Test the configured owner actions for `owner` and the corresponding outcomes for a separately authenticated `other` without bypass permissions. Include `admin` if administrative access is part of the policy. Do not assume all actions, especially LIST, are owner-filtered.
- **Global resource:** do not invent an owner. Test `admin` and a distinct authenticated persona representing the real domain role, with the permissions that policy grants or omits; assert allowed and forbidden actions according to that policy. Verify any explicitly public actions as public.
- **Anonymous:** use a fresh HTTP request/client with **no** `Authorization` header, auth cookie, inherited session, or other credentials; verify the outgoing request has none. Do not use `Given I login as anonymous` as proof of this: it may supply a token for a user named `anonymous`. If built-in steps always attach credentials, add a small test-only custom Cucumber step or supplementary HTTP test that sends the credential-free request. Assert the exact expected outcome (including permitted public access where applicable); distinguish missing credentials from an invalid token and from an authenticated but unauthorized user.

For a static set of users, replace the application's resolver and extend the framework mock. This is an illustrative **global product** policy: admin can act on everything, and a distinct catalog operator can list products but has no create permission; anonymous requests do not use either fixture. Assert those exact outcomes through HTTP rather than assuming this policy is universal:

```groovy
@Singleton
@Replaces(DBUserResolver)
class TestUserResolver extends AbstractMicronautUserResolverMock {
  @Override
  Map<String, User> getKnownUsers() {
    [
      admin: new User(id: UUID.fromString('11111111-1111-1111-1111-111111111111'), permissions: ['*']),
      catalogOperator: new User(id: UUID.fromString('22222222-2222-2222-2222-222222222222'), permissions: ['myapp.product.list'])
    ]
  }
}
```

Use `@Component`/`@Primary` and `AbstractSpringUserResolverMock` for Spring. The base mock publishes the alias map into the integration context, so `Given I login as catalogOperator` obtains a token for that test user. Confirm each alias resolves to its own UUID and permission set. For the illustrative policy, assert admin can create, catalogOperator can list but cannot create, and a credential-free request has the public or rejected outcome explicitly specified by the application. Fixture tokens are for test identity, not proof of production authentication.

If users are themselves persisted during scenarios, use a dynamic fixture pattern instead of keeping only a static map:

1. Replace the production resolver, but inject/delegate to production conversion logic where appropriate.
2. Keep both alias-to-user and UUID-to-user maps in the inherited mock.
3. Register seeded users after application startup.
4. Register newly created users in a test-only `AFTER CREATE` service behaviour so later steps can immediately `login as <alias>`.
5. Resolve database users first, then fall back to the inherited in-memory users/anonymous user.

This keeps authentication realistic while making scenario-created identities usable. Reset `inferredPermissions` per resolution; never let inferred permissions leak between requests or scenarios.

### Testing alternate bearer credentials

Some test helpers append an `Authorization` header instead of replacing the default token. A request with two bearer headers can still be authorized by the original/default credential, creating a false-positive API-key or forbidden-access test. For anonymous or alternate-credential requests, use a fresh request specification/client configured with the running test server's base URL, and verify that it does not inherit an `Authorization` header or authentication cookie from a previous request. For an alternate credential, explicitly add only the intended `Authorization: Bearer <api-key>` header, or use a project helper proven to replace the header and clear other credentials. Assert the expected success and absence of the original credential; repeat with an invalid/foreign key to prove which credential was used.

Authorization tests using a synthetic resolver establish policy behavior for the supplied identities; they do not prove authentication. Test authentication separately through the application's real resolver and credential workflow, including invalid and revoked credentials where applicable.

### Built-in Cucumber steps

```gherkin
# Authentication and scoped URL context
Given I login as administrator
Given the context is
  | organization | ${organization.id} |

# Generated CRUD; aliases save responses for later interpolation/assertion
When I list the products
When I list the products as productPage
When I create an empty product
When I create a product as widget with
  | name     | Widget                   |
  | category | [ id: '${category.id}' ] |
When I get a product with id ${widget.id} as fetchedWidget
When I update a product with id ${widget.id} with
  | name | Updated Widget |
When I delete a product with id ${widget.id}

# Field expansion/model drilling and request headers
Given the responses are expanded to contain category.name
Given the request contains header X-Reason with value "integration test"

# Generic success/failure and body assertions (failure alone does not assert an exact status)
Then the request succeeds
Then the request fails
Then the productPage request succeeds
Then the response contains 3 elements
Then the response element 0 contains
  | name | Widget |
Then the response contains element with
  | name | Widget |
Then the response does not contain element with
  | name | Deleted Widget |
Then the response path "errors" contains element with
  | field   | name             |
  | message | must not be null |
Then the response path "errors" contains 2 elements
Then the response matches products/widget.json
```

The available generic glue varies by the Apized test-module/Cucumber version. In particular, do not assume `/regex/` comparisons or `does not contain` steps are implemented merely because an older example documents them: undefined-step failures mean the project's installed glue does not support that phrase. Inspect the registered steps or run a narrow feature first. Prefer stable fixture matching (`Then the response matches ...`) and explicit positive path/element assertions; add a small project assertion step when a required negative or regex assertion is unavailable.

Important expression rules:

- Refer to stored values with `${alias.id}`, `${alias.roles[0]}`, etc. Do not use `<alias.id>` or `{alias.id}` outside a Scenario Outline example placeholder.
- DataTable values are evaluated as Groovy-like literals, allowing lists/maps such as `[ '${role.id}' ]` and `[ [ id: '${role.id}' ] ]`.
- Regex `/.../` support is version-dependent; verify the installed `org.apized` glue before using it. If unavailable, assert a stable fixture/path or add a focused custom assertion step.
- Booleans and numeric strings are compared as their response types.
- Response paths are dot-separated (`errors.0.message`, `content.0.name`), not JSONPath bracket syntax.
- `_` means the current scalar/object, useful when asserting primitive lists.
- `response matches file.json` loads `/payloads/file.json` from the test classpath.

For validation matrices, prefer `Scenario Outline` with explicit input, expected status, response path, field, and message columns. Cover success boundaries as well as null, too-short/long, invalid enum, duplicate-key, and authorization failures.

### Custom steps for custom endpoints

Extend `AbstractSteps`, initialize the shared runner/context once, use `testRunner.getClient(context)`, evaluate URLs and payload values through `context.eval(...)`, and always record the result with `context.addResponse(...)` so built-in assertions continue to work:

```groovy
class ProductSteps extends AbstractSteps {
  static TestRunner testRunner
  static IntegrationContext context

  @BeforeAll
  static void setup() {
    testRunner = IntegrationConfig.testRunner
    context = testRunner.context
  }

  @When('^I activate product ([^\\s]+)$')
  void activate(String id) {
    Response response = testRunner.getClient(context)
      .post(context.eval("/products/$id/activation").toString())

    context.addResponse(
      'product',
      (response.statusCode().intdiv(100) == 2),
      response.asString(),
      null
    )
  }
}
```

Use an `executeAs(user, closure)` helper for fixture creation that temporarily switches identity, and restore the old token in `finally`. Keep feature text business-oriented; do not duplicate generic HTTP mechanics in every project step.

For stateful protocols (for example passkeys), keep simulator state as instance fields so it is per scenario, while the framework runner/context stay static. Store parsed intermediate responses by alias and use the same simulator/key material throughout the scenario.

### External service mocks

Replace the real client/adapter with a bean that extends `AbstractServiceIntegrationMock`. Give it a stable `mockedServiceName`, record every invocation, and return configured expectations:

```groovy
@Singleton
@Replaces(CatalogClient)
class CatalogClientMock extends AbstractServiceIntegrationMock implements CatalogClient {
  CatalogClientMock(ObjectMapper mapper) { super(mapper) }

  @Override
  String getMockedServiceName() { 'CatalogClient' }

  @Override
  ProductDetails getProduct(UUID id) {
    execute('getProduct', [id: id], ProductDetails) { null }
  }
}
```

Drive and verify it from Gherkin:

```gherkin
Given I expect service CatalogClient to respond with
  | getProduct | { "name": "Widget" } |
When I get a product with id ${product.id}
And I get the executions of getProduct from service CatalogClient as catalogCalls
Then the catalogCalls response contains 1 element
And the catalogCalls response element 0 contains
  | id | ${product.id} |
```

Expectation values can use `classpath:/payloads/...`; mock response templates may interpolate invocation arguments. All expectations and execution history are cleared before each scenario. Mock true boundaries (OAuth clients, ESB/message adapters, remote APIs), not repositories or generated services.

### Test-only controller

When a workflow needs an opaque value that the public API intentionally hides (verification code, reset token, captured event), add a controller under `src/test` extending `MicronautTestController` or `SpringTestController`, and expose the smallest read-only endpoint needed by the steps:

```groovy
@Transactional
@Controller('/integration')
class TestController extends MicronautTestController {
  @Inject UserService userService

  @Get('/users/{userId}/verificationCode')
  HttpResponse<String> verificationCode(UUID userId) {
    HttpResponse.ok(userService.get(userId).verificationCode)
  }
}
```

Because it lives in test sources, it cannot ship in the production artifact. Use it only to bridge otherwise inaccessible state; test public behavior through public endpoints.

### Coverage checklist

For each generated model or custom workflow, cover:

- happy-path CRUD/custom action and persisted response;
- bean-validation boundaries and structured `errors` assertions;
- access outcomes for domain personas, including a credential-free anonymous request and distinct authenticated identities; cover owner versus other only when ownership is implemented, otherwise test the global permission policy;
- relationship add/replace/remove and model drilling where relevant;
- behaviour side effects (hashing/defaults/events) through observable results;
- external calls through expectations plus captured argument assertions;
- transaction/database constraints using the real test database;
- scenario isolation (each scenario passes alone and in the full suite).

Do not assert secrets or irreversible transformed values directly when the public contract hides them. Assert that the clear text is absent, authenticate through the real workflow, inspect an intentionally test-only endpoint, or verify downstream calls instead.

---
