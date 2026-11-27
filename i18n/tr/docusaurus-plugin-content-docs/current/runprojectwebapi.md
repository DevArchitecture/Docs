---
id: runprojectwebapi
title: Web API Projesini Çalıştırma
---

WebAPI **.NET 10** üzerinde çalışır ve **`/api/v1`** altında sürümlenmiş bir REST yüzeyi sunar.
Swagger Production dışında (Development, Staging) **`https://localhost:5101/swagger`** adresindedir.

## Çalıştırma profilleri

Profiller `WebAPI/Properties/launchSettings.json` içindedir. Hepsi aynı portları kullanır:

| Profil | Ortam | Veritabanı |
|--------|-------|------------|
| `Dev_Development` | `Development` | **InMemoryDb** — veritabanı kurulumu gerekmez |
| `Dev_Staging` | `Staging` | PostgreSql / MsSql (bkz. `appsettings.Staging.json`) |
| `Dev_Production` | `Production` | PostgreSql / MsSql (bkz. `appsettings.Production.json`) |
| `IIS Express` | `Development` | InMemoryDb |
| `Docker` | `Docker` | InMemoryDb (bkz. [Docker ve CI](docker)) |

HTTP: **5100**, HTTPS: **5101**.

Komut satırından:

```bash
dotnet watch run --project ./WebAPI/WebAPI.csproj
```

`Development` profili için ek yapılandırma gerekmez — `appsettings.Development.json` içindeki örnek
JWT anahtarı yerelde kabul edilir.

## JWT imzalama anahtarı (Staging, Production, Docker)

`WebAPI/appsettings.json` **anahtarsız** gelir ve `TokenOptions:SecurityKey` yoksa veya 32 byte'tan
kısaysa API başlangıçta hata verir. Anahtarı yapılandırma üzerinden sağlayın:

```bash
export TokenOptions__SecurityKey="$(openssl rand -base64 32)"
dotnet run --project ./WebAPI/WebAPI.csproj --launch-profile Dev_Staging
```

Bu depoda yayınlanmış anahtarlar `Development` dışında reddedilir. Ayrıntı: [Güvenlik](security).

## Varsayılan yönetici hesabı

Başlangıçta `OperationClaimCreatorMiddleware` tarafından eklenir:

| | |
|---|---|
| **Kullanıcı adı** | `admin@adminmail.com` |
| **Şifre** | `Q1w212*_*` |

Swagger üzerinden **`POST /api/v1/auth/login`** ile giriş yapın, dönen access token'ı **Authorize**
düğmesine girin.

> Geliştirme dışındaki hiçbir ortama geçmeden önce bu şifreyi değiştirin.

## Kullanılabilir modüller

| Modül | Controller |
|-------|------------|
| Kimlik doğrulama | `Auth` — `login`, `refresh-token`, `logout`, `register`, `forgot-password`, `user-password`, `verify` |
| Kullanıcılar | `Users` |
| Gruplar ve grup claim'leri | `Groups`, `GroupClaims`, `UserGroups` |
| İşlem ve kullanıcı claim'leri | `OperationClaims`, `UserClaims` |
| Çoklu dil | `Languages`, `Translates` |
| Loglar | `Logs` |
| Showcase / cache demosu | `Showcase` |

## Operasyonel uç noktalar

| Uç nokta | Amaç |
|----------|------|
| `/swagger` | API dokümantasyonu (Production dışında) |
| `/healthz` | sağlık kontrolleri, Docker ve CI kullanır |
| `/jobs` | Hangfire dashboard (`TaskSchedulerOptions:Path`, aynı bölümdeki basic auth) |
| `/api/v1/users` | sayfalı liste, bkz. [Sayfalama](pagination) |

## Yapılandırma bölümleri

`WebAPI/appsettings.json` içinde `TokenOptions`, `EmailConfiguration`, `AppSettings`,
`MessageBrokerOptions`, `CacheOptions`, `TaskSchedulerOptions`, `RateLimiting`,
`ElasticSearchConfig`, `MongoDbSettings` ve `SeriLogConfigurations` bulunur. Ortama özel değerler
`appsettings.<Ortam>.json` veya ortam değişkenlerine yazılmalıdır.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
