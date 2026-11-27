---
id: projectlayers
title: Architecture
---

The hierarchy and workflow between the project layers are in the following order.
When developing manually, the development can be done by maintaining the following order.
However, using the **DevArchitecture Code Generator** (or [`scripts/scaffold.sh`](scaffold-cli)) is
recommended by the **DevArchitecture** developer team.

```
Entities  →  DataAccess  →  Business  →  WebAPI  →  clients/*
                              ↑
                            Tests
```

## Core

It includes all core systems of the **DevArchitecture** infrastructure.

This layer includes Cross Cutting Concern, Generic Repository, Jwt, Mail, RabbitMQ, Elastic Search,
caching, Hangfire scheduling and result types. It is the layer where structures are presented
ready-made with AOP methods and/or single-line codes.

No specific changes are expected. As the **DevArchitecture** team, necessary updates
and additional developments are constantly being made by us. However, there is no
harm in changing it as desired. You can change it yourself for project needs or
you can contact us.

## Entities

It is the layer where you will represent the database entities of your project.
This is the layer where you define these entities as relational database or
document-oriented database objects.

- Relational entities implement **`IEntity`** and live under `Entities/Concrete`.
- Document-oriented entities inherit **`DocumentDbEntity`**.
- DTOs shared with the API live under `Core/Entities/Dtos`.

This layer is the first entry point in the development of a project. All layers are formed through a class created here.

## DataAccess

It is the data access layer of your project. This layer is the layer where database relations are made, Contexts are determined and database access technologies are used (EFCore, MongoDb etc.).

`ProjectDbContext` lives under `DataAccess/Concrete/EntityFramework/Contexts`; repositories and
configurations sit next to it.

## Business

It is the layer where all the business rules of your project will be written and integration mechanisms will be placed.
Thanks to the ***CQRS*** approach, you can present all the rules in a flexible structure. Service delivery can be performed
in accordance with monolithic or microservice architectures.

Handlers live under `Business/Handlers/<Entity>/{Commands,Queries}`, validation rules under
`ValidationRules`, and external service adapters under `Business/Adapters`.

`Business/Startup.cs` is where Autofac registration, environment-specific service configuration and
database selection happen.

## Tests

It is the test layer of your project. All business rule tests are written here under the relevant units.

| Folder | Contents |
|--------|----------|
| `Tests/Business` | handler and service tests |
| `Tests/Core` | core utilities, including JWT validation |
| `Tests/WebAPI` | API integration tests (pagination, token lifetime, revocation) |
| `Tests/Helpers` | token builders, mock interfaces, adapters |

See [Test Routines](testroutines).

## WebAPI

It is the API surface layer where your project will communicate with the front-end frameworks.
It comes with security mechanism. It expects a logged in user information for the entire API surface,
except for **Auth** module methods (`login`, `register`, `refresh-token`, …).

- Versioned routes: **`/api/v1/...`** (default 1.0, `x-dev-arch-version` header supported).
- JWT bearer authentication with `jti` revocation, rate limiting and global exception handling.
- Swagger with Bearer authorization outside Production.
- `/healthz` for health checks, `/jobs` for the Hangfire dashboard.

***User Management, Multi-Language Support, Performance Metrics, Authorization Modules*** are available ready-made.

## clients

The admin front-ends. They are separate applications, not part of the .NET solution:

| Folder | Stack |
|--------|-------|
| `clients/vue-admin` | Vue 3 + PrimeVue + Vite |
| `clients/angular-admin` | Angular 19 + PrimeNG |
| `clients/react-admin` | React 19 + PrimeReact + Vite |
| `clients/blazor-admin` | Blazor WebAssembly + Radzen |
| `clients/blazor-admin-server` | ASP.NET Core host for the WASM app |
| `clients/contracts` | shared request/response shapes |

See [Admin Clients](clients) for ports and commands.

## e2e

Playwright end-to-end tests for the Vue, Angular and React clients against a running WebAPI.
See [Test Routines](testroutines).

## UiPreparation (legacy)

It is the necessary installation project for the installation of the original *Angular* interface. It was
used to visually present the capabilities of the ***DevArchitecture*** project and to guide the developers.
It also contains a **Flutter** sample.

***Note: Prefer `clients/angular-admin` for new Angular work; `UiPreparation` is optional.***

## Other folders

| Folder | Purpose |
|--------|---------|
| `scripts` | `scaffold.sh`, `smoke-webapi.sh`, `export-openapi.sh` |
| `docs` | migration notes, pagination example, release playbooks |
| `shared` | analyzer rules shared by all projects |

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
