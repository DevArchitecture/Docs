---
id: database
title: Veritabanı Altyapısı
---

- **Entity Framework Core** destekleyen tüm veritabanları kullanılabilir.
- Varsayılan olarak **InMemoryDb**, **PostgreSql** ve **Microsoft SqlServer** desteğiyle gelir.
- İlişkisel veritabanlarına ek olarak **MongoDB** desteğiyle NoSQL veritabanlarıyla çalışma imkânı sunar.
- Entity Framework Core ile çalışabilen veritabanı sürümleri için
  [Entity Framework Core Providers](https://docs.microsoft.com/en-us/ef/core/providers/?tabs=dotnet-core-cli)
  bağlantısını kullanabilirsiniz.

## Çözümdeki sağlayıcılar

| Sağlayıcı | Context | Bağlantı dizesi anahtarı | Not |
|-----------|---------|--------------------------|-----|
| InMemory | `Business/Fakes/DArch/DArchInMemory.cs` | `DArchInMemory` | Development ve Docker profilleri; veritabanı gerekmez |
| PostgreSQL | `ProjectDbContext` (varsayılan) | `DArchPgContext` | Staging ve Production varsayılanı |
| Microsoft SqlServer | `MsDbContext` | `DArchMsContext` | `ProjectDbContext` yerine `MsDbContext` kaydedin |
| Oracle | `OracleDbContext` | `DArchOracleContext` | Sağlayıcı varsayılan olarak referans edilmez |
| MySQL | `MySqlDbContext` | `DArchMySqlContext` | Sağlayıcı varsayılan olarak referans edilmez |
| MongoDB | `MongoDbContext` | `MongoDbSettings` | Doküman depoları, loglar ve ElasticSearch tarzı veri |

Context sınıfları `DataAccess/Concrete/EntityFramework/Contexts` altındadır. `ProjectDbContext`, sağlayıcı
yapılandırılmadığında `OnConfiguring` içinde Npgsql'e düşer; bu yüzden ilk dağıtımda PostgreSQL en kolay
yoldur.

Sağlayıcı değiştirmek için [Veritabanı Seçimi ve Yapılandırması](databaseselection), sağlayıcı bazlı
migration oluşturmak için [Migration Yönetimi](migration) sayfalarına bakın.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
