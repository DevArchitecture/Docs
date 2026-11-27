---
id: cache
title: Cache and Cache Remove Aspect
---
### Preliminary information

**DevArchitecture** comes with support for **Microsoft Memory Cache** and **Redis Cache**.
The active implementation is chosen in **`Core/DependencyResolvers/CoreModule.cs`**:

- `AppSettings:Mode` = `Development` → **`MemoryCacheManager`**
- any other mode → **`RedisCacheManager`**, built from the `CacheOptions` section; if Redis cannot be
  initialised, it falls back to memory

To pin one implementation, replace the registration in that class:

```csharp
using Core.CrossCuttingConcerns.Caching.Microsoft;
services.AddSingleton<ICacheManager, MemoryCacheManager>();
```

or

```csharp
using Core.CrossCuttingConcerns.Caching.Redis;
services.AddSingleton<ICacheManager, RedisCacheManager>();
```

`CacheOptions` in `WebAPI/appsettings.json` (`Host`, `Port`, `Password`, `Database`) configures the Redis
connection. Redis is also required for token revocation to work across multiple API instances — see
[Security](security).

![](./../media/image49.png)

The library required for **CacheAspect** and **CacheRemoveAspect** Attributes comes from the **Core Layer**.
For the reference library, the following line is added between the usings.

**using Core.Aspects.Autofac.Caching;**

`CacheAspect` stores the returned result under a key built from the request type and its properties, and
returns that value until the duration expires. `CacheRemoveAspect` clears every key that matches its
pattern (`GetGroup`, `GetUser`, …) after a successful command, so create/update/delete operations refresh
the lists. `MemoryCacheManager` keeps a registry of the keys it writes, so pattern removal works the same
way with the in-memory provider and with Redis.

### Using Cache Aspect

**Cache Aspects** are used as **Attributes** on **Handle** methods in **Query** classes located under **Business -> Handlers -> 'ClassName' -> Queries** folder.

![](./../media/image45.png)

 It is especially recommended to use for return type ***IEnumerable*** and its subtypes
 (**List, Array etc.**). Its use is shown on the image below.

![](./../media/image46.png)

It takes an **int** value named **duration** as a parameter in the **CacheAspect** attribute. This value is 60 minutes by default.
The duration can be increased or decreased according to the importance of the method on which it is used and the
requirements of the architectural design.

> **Caution:** the key is built from the request properties, not from the HTTP context. Do not put
> `CacheAspect` on a query that resolves the current user inside the handler without a user id in the
> request — every caller would receive the first user's result. Cache that data per user explicitly;
> `GetUserClaimsFromCacheQuery` reads `UserIdForClaim={userId}` and therefore has no `[CacheAspect]`.

### Using Cache Remove Aspect

**CacheRemoveAspects** are used as **Attributes** on **Handle** methods in **Command** classes located under
**Business -> Handlers -> 'ClassName' -> Commands** folder.

![](./../media/image47.png)

This method takes a **pattern** as a **string** indicating that it will scan the **"Get"** methods of the relevant class.
It finds the marked values of these methods on the cache, deletes them and adds them back to the cache mechanism.
In this way, the newly added, updated and deleted records are cached again.

If the pattern is omitted, the aspect derives it from the command type name
(`CreateProductCommandHandler` → `GetProduct`).

![](./../media/image48.png)

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
