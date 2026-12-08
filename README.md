# Quarkus: Building and Deploying a Java REST Application

Technical presentation for **Team Project – IT**, Vistula University (lecturer: Jakub Sitek), December 2026.
Topic **A12 – Quarkus: Building and Deploying a Java REST Application**. Track: **basic (theoretical presentation, ≥ 40 minutes)**.

## Authors and contributions

| Student ID | Name | GitHub | Contribution |
|---|---|---|---|
| **73502** | Dastan Zharylkassyn | [dastan73502](https://github.com/dastan73502) | Parts 1–3: why Quarkus, build-time architecture, getting started, dev mode and Dev Services, REST resources, JSON/DTOs, CDI and layered architecture; slide design |
| **73971** | Sultan | [s73971](https://github.com/s73971) | Parts 4–6: configuration and profiles, Bean Validation and error mapping, Hibernate ORM/Panache, data model and Flyway, testing, packaging, JVM vs native, deployment; references |

Both authors reviewed the full script, the speaker notes and the final recording. See the Git history of this repository for individual commits.

## Links

- GitHub repository: https://github.com/dastan73502/quarkus-rest-presentation
- YouTube recording: https://www.youtube.com/watch?v=VIDEO_ID
- PowerPoint (editable, with full speaker notes): [presentation.pptx](presentation.pptx) — https://github.com/dastan73502/quarkus-rest-presentation/blob/main/presentation.pptx
- PDF copy (optional): [presentation.pdf](presentation.pdf)

## About the presentation

The presentation explains what Quarkus is, why it moves framework work from runtime to build time, and how its standard building blocks
(Jakarta REST, CDI, configuration, Bean Validation, Hibernate ORM with Panache, Flyway, testing tools and packaging options) fit together
into a layered Java REST application backed by PostgreSQL. The running example is a small inventory domain (products and categories).

The recording uses AI-generated narration (permitted by the assessment rules). The narration is identical to the speaker notes in `presentation.pptx`.
Recording length: **47:34** (44 slides).

## Learning objectives

After watching, the viewer should be able to:

1. Explain why Quarkus performs discovery and wiring at build time and what this means for startup time and memory.
2. Describe the structure of a Quarkus project, the role of extensions and the platform BOM, dev mode and Dev Services.
3. Design a layered REST API (resource → service → repository → database) with Jakarta REST, JSON DTOs and CDI.
4. Configure an application with `application.properties`, profiles (dev, test, prod) and environment variables.
5. Validate input with Bean Validation and map exceptions to meaningful HTTP status codes (400, 404, 409).
6. Persist entities and relations in PostgreSQL with Hibernate ORM/Panache and version the schema with Flyway.
7. Test the API with `@QuarkusTest` and RestAssured, package the application and compare JVM and native builds.

## Contents and timestamps

- 00:00 Introduction
- 01:05 Agenda and learning objectives
- 03:33 Part — Why Quarkus
- 09:06 Part — Getting started
- 15:28 Part — REST and CDI
- 25:48 Part — Configuration and validation
- 30:51 Part — Persistence
- 37:28 Part — Testing and deployment
- 46:09 References
- 46:57 Closing

## Outline

1. **Why Quarkus** — classic Java in the cloud, what Quarkus is, build-time augmentation, conceptual comparison with Spring Boot
2. **Getting started** — creating a project (CLI, Maven plugin, code.quarkus.io), project structure, extensions and BOM, dev mode, Dev UI, Dev Services
3. **REST and CDI** — HTTP methods and status codes, resource classes, JSON and DTOs, `201 Created` with `Location`, CDI scopes and constructor injection, layered architecture, life of a POST request
4. **Configuration and validation** — `application.properties`, `@ConfigMapping`, profiles and environment variables, Bean Validation, `@ServerExceptionMapper`
5. **Persistence** — JPA concepts, Panache repositories, relations and `@Transactional`, data model, datasource configuration and Flyway migrations
6. **Testing and deployment** — `@QuarkusTest` with RestAssured, testing strategy, fast-jar and uber-jar packaging, JVM vs native, containers, health checks, Kubernetes, best practices

## Repository structure

```text
├── README.md
├── presentation.pptx   # editable slides with full speaker notes
└── presentation.pdf    # optional viewing copy
```

This is a theoretical presentation (basic track); code fragments shown on the slides are illustrative examples and no runnable application is part of this submission.

## References

- Quarkus guides — https://quarkus.io/guides/
- Quarkus REST — https://quarkus.io/guides/rest
- CDI reference — https://quarkus.io/guides/cdi-reference
- Configuration reference — https://quarkus.io/guides/config-reference
- Hibernate ORM with Panache — https://quarkus.io/guides/hibernate-orm-panache
- Validation with Hibernate Validator — https://quarkus.io/guides/validation
- Flyway — https://quarkus.io/guides/flyway
- Testing your application — https://quarkus.io/guides/getting-started-testing
- Dev Services overview — https://quarkus.io/guides/dev-services
- Building a native executable — https://quarkus.io/guides/building-native-image
- Container images — https://quarkus.io/guides/container-image
- Jakarta EE specifications — https://jakarta.ee/specifications/
