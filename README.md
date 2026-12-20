# PlainData

**Spring Data interfaces. Plain SQL. Generated Java. No runtime magic.**

PlainData aims to generate simple, readable JDBC repository implementations at Java compilation time — like MapStruct for SQL. This repository is currently an **initial multi-module scaffold**, not a working persistence library.

## Design goals

- Compile-time repository generation with ordinary Javac annotation processing.
- Explicit SQL, `PreparedStatement`, typed bindings and direct `ResultSet` mapping.
- No reflection, dynamic repository proxies, runtime SQL DSL, or PlainData execution engine.
- Spring-free core with optional Spring Data and Spring Boot integrations.
- Standard JVM builds without Spring AOT or GraalVM requirements.

## Modules

| Module | Purpose |
| --- | --- |
| [`plaindata-annotations`](./plaindata-annotations/) | Public annotations for PlainData repository declarations and explicit SQL. |
| [`plaindata-processor`](./plaindata-processor/) | Compile-time JDBC code generator using Java annotation processing. |
| [`plaindata-spring-data`](./plaindata-spring-data/) | Optional Spring Data Commons API adapter. |
| [`plaindata-spring-data-processor`](./plaindata-spring-data-processor/) | Compile-time generation for compatible Spring Data repository declarations. |
| [`plaindata-spring-boot-autoconfigure`](./plaindata-spring-boot-autoconfigure/) | Spring Boot configuration for generated repositories. |
| [`plaindata-spring-boot-starter`](./plaindata-spring-boot-starter/) | Thin Spring Boot starter for PlainData's Spring integrations. |
| [`plaindata-integration-tests`](./plaindata-integration-tests/) | Database and compilation integration tests. |
| [`plaindata-benchmarks`](./plaindata-benchmarks/) | Reproducible performance benchmarks. |

See [AGENTS.md](AGENTS.md) for architectural boundaries and a navigation guide.

## Build

Java 17+ and Maven are expected.

```bash
mvn verify
```

All modules are currently empty Maven scaffolds; there is no generated repository functionality yet.

This project is independent and is not affiliated with or endorsed by the Spring project.
