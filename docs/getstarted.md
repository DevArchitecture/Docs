---
id: getstarted
title: Getting Started
author: Veli GÖRGÜLÜ
hide_table_of_contents: true
slug: /
---

**DevArchitecture** is an ***Open Source*** software. It will continue with **Open Source** support as long as it exists.

**DevArchitecture** is a fast software development infrastructure suitable
for modular **PnP** (Plug and Play) architecture, adopting **CQRS**
(Command Query Responsibility Segregation) and **AOP** (Aspect Oriented Programming)
approaches, focusing on **SOLID** principles and **Clean Architecture** methods.

**DevArchitecture** is a software development infrastructure suitable for individual,
small-medium sized software houses and corporate software teams in terms of its
powerful and flexible architecture.

## What is included

| | |
|---|---|
| **Backend** | **.NET 10** (`net10.0`), ASP.NET Core Web API, entity framework core, Autofac, MediatR |
| **API surface** | Versioned REST at **`/api/v1`** (`x-dev-arch-version` header supported), Swagger with JWT authorization |
| **Databases** | **InMemoryDb** (development), **PostgreSql**, **MsSql**, **MongoDB** |
| **Admin clients** | **Vue 3**, **Angular 19**, **React 19**, **Blazor WebAssembly** + Blazor Server host (see [Admin Clients](clients)) |
| **Samples** | Legacy Angular Material dashboard and a Flutter sample under `UiPreparation/` |
| **Cross-cutting** | Cache, log, transaction, validation aspects; multi-language; RabbitMQ; ElasticSearch; Hangfire jobs; rate limiting |
| **Tooling** | Visual Studio Code Generator, `scripts/scaffold.sh` CLI, Playwright E2E, GitHub Actions CI |

Database infrastructure migration can be achieved with a single-line configuration change.

It comes with an advanced **User Management** and **Multi-Language** Support.
Users can be **authorized** based on **person, command, query, group and screen**.
You can use the security infrastructure in corporate and individual projects without any problems.

With the **DevArchitecture Code Generator** you only write the class that represents the database
and instantly show your system visually with the codes produced for all layers. The same job can be
done from a terminal with [`scripts/scaffold.sh`](scaffold-cli).

## Next steps

1. [Installation and Development Requirements](setup)
2. [Creating a New Project](newproject)
3. [Running The Web API Project](runprojectwebapi)
4. [Admin Clients](clients)
5. [Security: JWT, rate limiting and token revocation](security)

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
