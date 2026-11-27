---
id: databaseselection
title: Database Selection and Configuration
---

## Business Layer
### Startup Class

`Business/Startup.cs` is where Autofac registration, Hangfire and environment-specific service
configuration are set up. The environment (Development, Staging, Production, Docker) selects which
`Configure*Services` method runs.

### ConfigureDevelopmentServices Method

Registers `DArchInMemory` — an EF Core **InMemory** context that seeds fake data. No database setup is
required.

```csharp
services.AddDbContext<ProjectDbContext, DArchInMemory>(ServiceLifetime.Transient);
```

`ConfigureDockerServices` calls this method as well, so the container image runs without a database.

### ConfigureStagingServices / ConfigureProductionServices

Both register `ProjectDbContext`:

```csharp
services.AddDbContext<ProjectDbContext>();
```

`ProjectDbContext.OnConfiguring` uses **Npgsql** with the **`DArchPgContext`** connection string when no
other provider is configured, so **PostgreSql** is the default target.

## Switching to Microsoft SqlServer

Register `MsDbContext` (it derives from `ProjectDbContext`) instead:

```csharp
services.AddDbContext<ProjectDbContext, MsDbContext>();
```

and fill `DArchMsContext` in `appsettings.Staging.json` / `appsettings.Production.json`.

[Download MsSql](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)

## Connection strings

Connection strings live under `ConnectionStrings` in the environment file:

```json
"ConnectionStrings": {
  "DArchPgContext": "Host=localhost;Port=5432;Database=TestDb;Username=postgres;Password=test",
  "DArchMsContext": "data source=(localdb)\\MSSQLLocalDB;initial catalog=TestDb;persist security info=False;user id=sa;password=test;"
}
```

| Key | Provider |
|-----|----------|
| `DArchInMemory` | EF InMemory (Development) |
| `DArchPgContext` | PostgreSQL |
| `DArchMsContext` | SqlServer |
| `DArchOracleContext` | Oracle |
| `DArchMySqlContext` | MySQL |

[Download PostgreSql](https://www.postgresql.org/download/)

## MongoDB

MongoDB is configured separately under `MongoDbSettings` (`ConnectionString`, `DatabaseName`) and is
used for document entities, logs and caching scenarios. It runs alongside the relational context, not
instead of it.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
