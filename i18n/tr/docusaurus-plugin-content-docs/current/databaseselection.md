---
id: databaseselection
title: Veritabanı Seçimi ve Yapılandırması
---

## Business Katmanı
### Startup Sınıfı

`Business/Startup.cs`; Autofac kaydı, Hangfire ve ortama özel servis yapılandırmasının yapıldığı yerdir.
Ortam (Development, Staging, Production, Docker) hangi `Configure*Services` metodunun çalışacağını belirler.

### ConfigureDevelopmentServices Metodu

`DArchInMemory` kaydeder — sahte veri üreten EF Core **InMemory** context'i. Veritabanı kurulumu
gerekmez.

```csharp
services.AddDbContext<ProjectDbContext, DArchInMemory>(ServiceLifetime.Transient);
```

`ConfigureDockerServices` de bu metodu çağırır; container imajı veritabanı olmadan çalışır.

### ConfigureStagingServices / ConfigureProductionServices

İkisi de `ProjectDbContext` kaydeder:

```csharp
services.AddDbContext<ProjectDbContext>();
```

`ProjectDbContext.OnConfiguring`, başka bir sağlayıcı yapılandırılmadığında **`DArchPgContext`** bağlantı
dizesiyle **Npgsql** kullanır; yani **PostgreSql** varsayılan hedeftir.

## Microsoft SqlServer'a geçiş

`ProjectDbContext`'ten türeyen `MsDbContext`'i kaydedin:

```csharp
services.AddDbContext<ProjectDbContext, MsDbContext>();
```

ve `appsettings.Staging.json` / `appsettings.Production.json` içindeki `DArchMsContext` değerini doldurun.

[MsSql indir](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)

## Bağlantı dizeleri

Bağlantı dizeleri ortam dosyasındaki `ConnectionStrings` bölümündedir:

```json
"ConnectionStrings": {
  "DArchPgContext": "Host=localhost;Port=5432;Database=TestDb;Username=postgres;Password=test",
  "DArchMsContext": "data source=(localdb)\\MSSQLLocalDB;initial catalog=TestDb;persist security info=False;user id=sa;password=test;"
}
```

| Anahtar | Sağlayıcı |
|---------|-----------|
| `DArchInMemory` | EF InMemory (Development) |
| `DArchPgContext` | PostgreSQL |
| `DArchMsContext` | SqlServer |
| `DArchOracleContext` | Oracle |
| `DArchMySqlContext` | MySQL |

[PostgreSql indir](https://www.postgresql.org/download/)

## MongoDB

MongoDB ayrı olarak `MongoDbSettings` (`ConnectionString`, `DatabaseName`) altında yapılandırılır ve
doküman varlıkları, loglar ve cache senaryoları için kullanılır. İlişkisel context'in yerine değil,
yanında çalışır.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
