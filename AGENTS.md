# AGENTS.md — PlainData repository guide

## Mission

PlainData is a **MapStruct-style, compile-time code generator for JDBC repositories**, with optional Spring Data and Spring Boot integration.

The desired output is ordinary, inspectable Java source: explicit SQL strings, `Connection`, `PreparedStatement`, typed `setXxx(...)` bindings, `ResultSet` reads, direct object construction, and predictable resource management. It should be possible to understand a generated repository without knowing PlainData internals.

This document is the root navigation guide for coding agents and contributors. Read it before choosing where to make a change.

## Module map

| Module | Responsibility | Must not do |
| --- | --- | --- |
| [`plaindata-annotations/`](plaindata-annotations/) | Small public annotations and compile-time API for repository declarations and explicit SQL. | Depend on Spring, JDBC execution infrastructure, or processor internals. |
| [`plaindata-processor/`](plaindata-processor/) | Spring-independent JSR 269 annotation processing, validation, SQL/binding analysis and Java source generation. | Introduce runtime query interpretation, reflection, Spring dependencies, or an ORM/DSL. |
| [`plaindata-spring-data/`](plaindata-spring-data/) | Optional Spring Data Commons adapter/API compatibility; document supported repository and mapping semantics. | Contaminate the Spring-free core; assume Spring Data's runtime proxy factories must execute queries. |
| [`plaindata-spring-data-processor/`](plaindata-spring-data-processor/) | Compile-time support for Spring Data repository interfaces, derived methods, and supported Spring annotations; reuse the core generator. | Duplicate the core JDBC code generator or rely on whole-application Spring AOT. |
| [`plaindata-spring-boot-autoconfigure/`](plaindata-spring-boot-autoconfigure/) | Optional Spring Boot wiring of generated implementations and transaction-aware JDBC connection handling. | Own SQL generation or require Spring Boot in core modules. |
| [`plaindata-spring-boot-starter/`](plaindata-spring-boot-starter/) | Thin dependency-only Spring Boot entry point. | Contain business logic or a separate runtime persistence engine. |
| [`plaindata-integration-tests/`](plaindata-integration-tests/) | End-to-end compilation and database tests: generated code, CRUD, SQL, transactions, bootstrapping. | Become a production dependency. |
| [`plaindata-benchmarks/`](plaindata-benchmarks/) | Reproducible benchmarks against handwritten JDBC and relevant alternatives. | Affect the production API or publish unsupported performance claims. |

The Maven aggregator is [`pom.xml`](pom.xml). Start a new change in the narrowest applicable module, and keep dependencies pointed toward the core rather than the other way around.

## Dependency direction

- `annotations` is lightweight and independent.
- `processor` may depend on `annotations`; it generates code and is **never needed for normal runtime execution**.
- `spring-data` may depend on `annotations` and Spring Data Commons.
- `spring-data-processor` may depend on the core processor and Spring Data compile-time APIs.
- `spring-boot-autoconfigure` may depend on the public Spring adapter and Spring Boot auto-configuration APIs.
- `spring-boot-starter` aggregates the required Spring modules, without application logic.
- Tests and benchmarks may depend on any production module; no production module may depend on tests or benchmarks.
- Do not silently add dependencies across module boundaries. Explain any new runtime dependency explicitly.

## Architectural invariants

1. **Plain JDBC, not an ORM.** Generated operations should execute explicit SQL through `PreparedStatement`, bind parameters with JDBC setters, use `ResultSet` directly, and close resources safely.
2. **Compile-time generation.** Use standard Java annotation processing (`javax.annotation.processing` / JSR 269), invoked during a normal Maven/Javac compilation. Do not require Spring AOT or GraalVM.
3. **No runtime magic.** No dynamic repository proxies, reflection-based object mapping, SQL execution DSL, runtime query parsers, or generic repository invocation engine.
4. **No PlainData execution runtime in the core.** Generated code should be ordinary Java/JDBC and capable of compiling independently of the PlainData processor and framework (subject to explicitly selected integrations, such as Spring transaction support).
5. **Explicit compatibility boundaries.** Spring Data API compatibility is a deliberate supported subset, not a promise to implement every Spring Data feature immediately. Fail clearly at compile time for unsupported declarations.
6. **Readable generated code.** Generate deterministic, reasonably formatted code with informative names and diagnostics. Favor straightforward code over abstractions that conceal JDBC.
7. **Correctness first.** Handle nulls, JDBC types, resources, exceptions, transactions, generated keys, and zero/one/many-row contracts explicitly. Do not claim correctness without tests.
8. **SQL-first design.** Keep authored SQL visible. Derived Spring Data methods may produce SQL at compile time, but no SQL interpretation should occur in a PlainData runtime layer.
9. **Framework isolation.** Core modules must work without Spring. Spring components are opt-in and should not force Spring dependencies on non-Spring consumers.
10. **No invented behavior.** This repository starts as a scaffold. Do not document proposed features as implemented until code and tests exist.

## Where to work

- **New annotation or declaration contract:** `plaindata-annotations`, then update processors and compilation tests.
- **Binding, SQL validation, generated method body, result mapping:** `plaindata-processor`.
- **Spring Data types / compatibility contracts:** `plaindata-spring-data`.
- **Spring Data query derivation or annotation interpretation:** `plaindata-spring-data-processor`.
- **Spring Boot registration / transaction-aware `DataSource` wiring:** `plaindata-spring-boot-autoconfigure`.
- **Starter dependency composition:** `plaindata-spring-boot-starter`.
- **Compilation, database, transaction and app-level regression tests:** `plaindata-integration-tests`.
- **Measured performance work:** `plaindata-benchmarks`.

When work spans modules, implement from the innermost contract outwards; add tests proving generated output and observable behavior. Keep the root README and this module map updated when responsibilities change.

## Testing expectations

- `mvn verify` from the repository root should remain the basic project check as implementation grows.
- Test annotation processing by compiling sample repositories and inspecting generated `.java` files, not only generated bytecode.
- Test generated SQL and parameter order with representative JDBC types and nullable values.
- Integration tests should cover PostgreSQL first, with Docker Compose as the planned database harness; keep tests opt-in or clearly marked when Docker is unavailable.
- Spring integration tests must prove ordinary JVM/Spring Boot operation **without** `spring.aot.enabled=true`.
- Test transaction participation against Spring's connection management; generated code must not accidentally open an unrelated connection.
- Benchmark comparisons need equivalent SQL, schema, dataset, warmup, metrics, and environment.

## Current status / implementation rules

The modules currently provide only Maven scaffolding, **not** functioning annotations, processors, Spring adapters, database tests, or benchmarks.

- Prefer small, working vertical slices over implementing every Spring Data feature at once.
- Do not add placeholder classes that pretend behavior exists.
- Do not add a framework dependency to the parent or core merely because the integration modules will need it later.
- Update this guide and the README as features are actually implemented.
- Use the `plaindata-*` naming convention for independent integrations; avoid suggesting official Spring affiliation.
