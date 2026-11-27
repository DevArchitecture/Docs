---
id: runprojectwebapi
title: Running The Web API Project
---

The WebAPI runs on **.NET 10** and exposes a versioned REST surface at **`/api/v1`**.
Swagger is enabled outside Production (Development, Staging) at **`https://localhost:5101/swagger`**.

## Launch profiles

Profiles are defined in `WebAPI/Properties/launchSettings.json`. All of them bind the same ports:

| Profile | Environment | Database |
|---------|-------------|----------|
| `Dev_Development` | `Development` | **InMemoryDb** — no database setup needed |
| `Dev_Staging` | `Staging` | PostgreSql / MsSql (see `appsettings.Staging.json`) |
| `Dev_Production` | `Production` | PostgreSql / MsSql (see `appsettings.Production.json`) |
| `IIS Express` | `Development` | InMemoryDb |
| `Docker` | `Docker` | InMemoryDb (see [Docker and CI](docker)) |

HTTP: **5100**, HTTPS: **5101**.

Command line:

```bash
dotnet watch run --project ./WebAPI/WebAPI.csproj
```

For the `Development` profile no configuration is required — the sample JWT key in
`appsettings.Development.json` is accepted locally.

## JWT signing key (Staging, Production, Docker)

`WebAPI/appsettings.json` ships **without** a signing key and the API fails fast at startup when
`TokenOptions:SecurityKey` is missing or shorter than 32 bytes. Provide it through configuration:

```bash
export TokenOptions__SecurityKey="$(openssl rand -base64 32)"
dotnet run --project ./WebAPI/WebAPI.csproj --launch-profile Dev_Staging
```

Keys that were published in this repository are rejected outside `Development`.
Details: [Security](security).

## Default admin account

Seeded at startup by `OperationClaimCreatorMiddleware`:

| | |
|---|---|
| **Username** | `admin@adminmail.com` |
| **Password** | `Q1w212*_*` |

Log in through Swagger with **`POST /api/v1/auth/login`**, then use the **Authorize** button with the
returned access token.

> Change the seeded password before any non-development deployment.

## Available modules

| Module | Controller |
|--------|------------|
| Authentication | `Auth` — `login`, `refresh-token`, `logout`, `register`, `forgot-password`, `user-password`, `verify` |
| Users | `Users` |
| Groups and group claims | `Groups`, `GroupClaims`, `UserGroups` |
| Operation and user claims | `OperationClaims`, `UserClaims` |
| Multi-language | `Languages`, `Translates` |
| Logs | `Logs` |
| Showcase / cache demo | `Showcase` |

## Operational endpoints

| Endpoint | Purpose |
|----------|---------|
| `/swagger` | API documentation (outside Production) |
| `/healthz` | health checks, used by Docker and CI |
| `/jobs` | Hangfire dashboard (`TaskSchedulerOptions:Path`, basic auth from the same section) |
| `/api/v1/users` | paged list, see [Pagination](pagination) |

## Configuration sections

`WebAPI/appsettings.json` contains `TokenOptions`, `EmailConfiguration`, `AppSettings`,
`MessageBrokerOptions`, `CacheOptions`, `TaskSchedulerOptions`, `RateLimiting`,
`ElasticSearchConfig`, `MongoDbSettings` and `SeriLogConfigurations`. Environment-specific values
belong in `appsettings.<Environment>.json` or environment variables.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
