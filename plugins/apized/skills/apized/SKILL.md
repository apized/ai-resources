---
name: apized
description: This skill should be used when the user asks to build an API, add a model, add an endpoint, create a new entity, implement a behavior, configure security, add federation, write a repository extension, or work with any part of the apized framework. Activates on questions like "how do I add a new model", "create a REST endpoint", "add a behavior", "configure permissions", or "use @Apized".
metadata:
  version: 1.1.0
  last_synced_commit: cafad86
---

# Apized Framework Guide

Apized is an annotation-driven JVM framework that auto-generates REST API infrastructure (controller, service, repository, deserializer) from a single annotated model class.

## How to use this skill

First inspect the target project's Apized version, engine, Gradle configuration, existing models, migrations, tests, and conventions. Framework behavior and test glue vary by version; distinguish supported requirements from observed project conventions. Read the relevant references below **before implementing**; paths are relative to this skill directory. Read multiple references when a task crosses domains.

| When working on… | Read |
|---|---|
| Models, behaviours, generated layers, extensions or custom controllers | [Models and extensions](references/models-and-extensions.md) |
| Any model, endpoint, behavior, migration or integration-test change | [Integration testing](references/testing.md) — action coverage, runners, personas, fixtures, and verified example |
| Authentication, permissions, ownership, secrets, or security-sensitive models | [Security](references/security.md); also read the testing reference for access cases |
| Routes, query features, relationships or frontend consumption | [API and consumers](references/api-and-consumers.md) |
| Federation, audit/events, tracing, locks, or MCP | [Integrations](references/integrations.md); also read security and testing for sensitive operations |

## Essential guardrails

- `@Apized` generates configured layers at compile time. Prefer generated CRUD, model drilling and extensions before custom endpoints; never edit generated sources. Confirm exact capabilities against the installed version.
- In Java examples and implementations, prefer imports and short names over inline fully qualified names; use fully qualified names when needed to disambiguate.
- Replace or exclude the permissive `MemoryUserResolver` in deployed environments; enforce fail-closed authorization and test distinct authenticated identities and genuinely credential-free requests. For ownership, prefer built-in `@Owner` permission inference and existing trusted assignment over custom behaviours or enrichers; verify the exact policy and version in [Security](references/security.md#1-owner). Do not invent ownership policies or assume nested model drilling independently authorizes related data.
- Never edit a Flyway migration already applied to a shared or reused database. Add a follow-on migration; recreate only databases confirmed disposable.
- Prove generated CRUD with an authorized HTTP mutation and subsequent persisted read, plus policy-specific denial; compilation or a blocked request alone is not proof of the pipeline. Use the project's Apized Cucumber integration suite and a disposable production-family database.
- Behavior-supplied persisted fields must be marked touched using model property names. Protect secrets from responses, audit/events and logs.
- Validate configured server and management TCP ports within 0–65535 (port 0 requests an ephemeral port where supported); verify bind addresses and collisions. Treat local database/auth defaults, including empty tokens, as development-only: deployed configurations must use appropriate secrets and fail closed. Run the project's YAML lint via its existing check task if configured; do not assume Apized supplies one.

## Project layout and model workflow

**Recommendation, not an Apized naming requirement:** group each domain API under a cohesive package, as the auth application does with `api.role`, `api.user`, and `api.apikey`. A mature consumer, Vivi (Apized 1.x), also colocates models and extensions by domain and groups lifecycle handlers in a `behaviour/` subpackage; this is an organizational example, not a framework requirement or evidence of current-version behavior. `api.plan` below is illustrative; package names do not themselves enable generated CRUD. Keep application/component scanning and entity discovery configured for your chosen packages.

```text
src/main/java/com/example/app/
  Application.java
  api/plan/
    Plan.java                        # @Entity + @Apized model
    PlanValidationBehaviour.java     # lifecycle handler bean
    PlanRepositoryExtension.java     # referenced by @Apized(extensions = ...)
    PlanController.java              # only for non-CRUD domain operations
  security/                          # production resolver, fail closed
src/main/resources/
  application.yml
  db/migration/V2__Create_plan.sql   # Flyway location if configured/default
src/test/groovy/com/example/app/integration/
  IntegrationTests.groovy            # engine/version-specific runner
  TestUserResolver.groovy            # replace real resolver, test sources only
  PlanSteps.groovy                   # only domain-specific steps
src/test/resources/
  application-test.yml               # disposable production-family database
  features/plan/create.feature
  payloads/plan/                     # optional response/request fixtures
```

When implementing a model, **start with the Apized integration suite**: choose the engine/version-matched `micronaut-test` or `spring-test`, its `MicronautTestServer` or `SpringBootTestServer` where supported by that version, and Cucumber features using the built-in login, generated CRUD and response assertions. Add a Flyway migration and test-only identity fixtures; run against a disposable database of the production family. Prove allowed create and subsequent read, and a distinct forbidden identity, through HTTP. See [Testing](references/testing.md#test-module-micronaut-test--spring-test) for runner and discovery caveats. Use focused Groovy/Spock specifications, or JUnit HTTP tests where the project uses JUnit, *in addition* for protocol details, special authentication headers, serialization or edge cases that generic steps cannot express; they do not replace the Apized feature suite.

## Gradle Setup (consumer project)

Follow the target project's existing version-management convention. If it uses a Gradle version catalog, share version references there for the Apized plugin and directly declared framework modules when the chosen release requires alignment; centralize other explicitly declared versions, such as Spock and Testcontainers, according to the same convention. A catalog is useful, not an Apized requirement. When centralizing dependency declarations in a catalog, use versionless library aliases for dependencies managed by an existing platform or BOM; do not pin versions just to add aliases. Avoid duplicating or overriding versions already managed by a plugin or BOM without a reason, and verify the actual resolved dependency graph. Treat the apized-auth release version separately rather than assuming it matches the framework; verify compatibility and artifact availability as described in [Security](references/security.md).

**Release status:** The public GitHub release/tag list checked for this guidance ends at 2.0.3. Automatic platform import is implemented in the 2.0.4-SNAPSHOT development workspace; its first released version is not confirmed. Do not assume 2.0.2 or 2.0.3 imports the BOM. The explicit optional-module versions below remain appropriate when the selected release lacks platform management. Verify that the matching plugin, BOM and modules are actually published and resolvable before adopting a release.

**Micronaut:**
```gradle
plugins {
  id 'org.apized.micronaut' version "$apizedVersion"
}

dependencies {
  annotationProcessor 'io.micronaut.openapi:micronaut-openapi'              // optional: OpenAPI docs
  implementation "org.apized:micronaut-tracing:$apizedVersion"              // optional: OTEL tracing
  implementation "org.apized:micronaut-messaging-rabbitmq:$apizedVersion"   // optional: RabbitMQ events
  implementation "org.apized:micronaut-distributed-lock:$apizedVersion"     // optional: distributed locks
  implementation "org.apized:micronaut-mcp:$apizedVersion"                  // optional: MCP tool generation
}
```

The Micronaut plugin reads `apized.properties` at the project root to select the SQL dialect and automatically add the matching JDBC driver and Flyway dependency:

```properties
# apized.properties
dialect=POSTGRES   # H2 | MYSQL | POSTGRES | SQL_SERVER | ORACLE | ANSI (default)
```

**Spring:**
```gradle
plugins {
  id 'org.apized.spring' version "$apizedVersion"
}

dependencies {
  implementation "org.apized:spring-tracing:$apizedVersion"              // optional: OTEL tracing
  implementation "org.apized:spring-messaging-rabbitmq:$apizedVersion"   // optional: RabbitMQ events
  implementation "org.apized:spring-distributed-lock:$apizedVersion"     // optional: distributed locks
  implementation "org.apized:spring-mcp:$apizedVersion"                  // optional: MCP tool generation
}
```

The apized Gradle plugin handles annotation processor wiring and code generation configuration automatically. In the inspected 2.0.4-SNAPSHOT Micronaut plugin it also applies Groovy/Micronaut application support and supplies `micronaut-core`, `micronaut-test`, JDBC, Flyway integration and dialect-specific runtime drivers. Do not assume the same dependency graph for Spring or another release: inspect its plugin and resolved dependencies. Adding an already-supplied test dependency is redundant; tracing, messaging, locks, OpenAPI and MCP remain opt-in. Auth 2.0.3 explicitly adds the MCP annotation processor as well as implementation; check the target release's processor requirements.

**Development implementation, not a confirmed release:** Both `org.apized.micronaut` and `org.apized.spring` add their engine's core as `implementation` and `annotationProcessor`, and its test module as `testImplementation`. They import `org.apized:apized-bom:<plugin-version>` as an ordinary Gradle platform into `implementation`, `compileOnly`, `testCompileOnly`, `annotationProcessor`, and `testAnnotationProcessor`. Standard Java configuration inheritance covers main and test classpaths; custom configurations may need their own import. Optional modules are still opt-in; when a published plugin and BOM with this behavior are available, their managed modules can be declared without explicit versions. The BOM does not manage independently versioned apized-auth or third-party dependencies.

The platform is not enforced and has no plugin-provided opt-out. Normal Gradle conflict resolution applies: a higher explicit version may be selected, while a lower request alone need not override the platform constraint. Strict constraints or resolution rules can change selection and introduce incompatibilities; inspect the resolved graph. Local consumer checks using synthetic module metadata resolved versionless tracing dependencies for both engines and checked processor configurations, but did not execute a real processor or establish a supported Gradle-version matrix (the checks used Java 21 and Gradle 8.10.1). The BOM publication is integrated with GitHub Packages; plugin portal publication is separate. Its generated POM is intended for Maven `dependencyManagement` import (`type` `pom`, `scope` `import`), but an actual Maven consumer has not been verified.

The development plugins already add the Apized GitHub Packages repository; do not require a duplicate declaration. When authentication is needed, configure the existing repository using consumer-provided environment variables or Gradle properties with least-privilege package-read credentials. Other dependencies may require repositories such as Maven Central. Check the target plugin version's repository behavior and see [Security](references/security.md#package-repository-credentials) for credential exposure and rotation guidance.

**Prove runtime generation:** inspect generated source/route after compilation, then boot the application with migrations and a known least-privilege resolver. An authorized HTTP create followed by a GET that returns the persisted value exercises routing, serde, service and database; assert the actual status/body. Separately assert a forbidden identity fails for the expected permission. Compilation proves neither bean/route registration nor persistence, and a 401/403 alone can be produced by a filter before the generated controller runs.
