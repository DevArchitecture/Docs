---
id: cache
title: Cache ve Cache Remove Aspect Kullanımı
---
### Ön Bilgi
**DevArchitecture** **Microsoft Memory Cache** ve **Redis Cache** desteğiyle gelir.
Aktif uygulama **`Core/DependencyResolvers/CoreModule.cs`** içinde seçilir:

- `AppSettings:Mode` = `Development` → **`MemoryCacheManager`**
- diğer tüm modlar → **`RedisCacheManager`**, `CacheOptions` bölümünden oluşturulur; Redis başlatılamazsa
  belleğe düşer

Tek bir uygulamayı sabitlemek için bu sınıftaki kaydı değiştirin:

```csharp
using Core.CrossCuttingConcerns.Caching.Microsoft;
services.AddSingleton<ICacheManager, MemoryCacheManager>();
```

ya da

```csharp
using Core.CrossCuttingConcerns.Caching.Redis;
services.AddSingleton<ICacheManager, RedisCacheManager>();
```

`WebAPI/appsettings.json` içindeki `CacheOptions` (`Host`, `Port`, `Password`, `Database`) Redis
bağlantısını yapılandırır. Token iptalinin birden çok API örneğinde çalışması için de Redis gerekir —
bkz. [Güvenlik](security).

![](./../../../../media/image49.png)

**CacheAspect** ve **CacheRemoveAspect** Attibuteleri için gerekli kütüphane ***Core Katmanı*** altından gelmektedir.
Referans kütüphanesi için aşağıdaki satır usingler arasına eklenir.

**using Core.Aspects.Autofac.Caching;**

`CacheAspect` dönen sonucu istek tipi ve özelliklerinden oluşturulan bir anahtarla saklar ve süre
dolana kadar bu değeri döndürür. `CacheRemoveAspect` başarılı bir komuttan sonra pattern'ine (`GetGroup`,
`GetUser`, …) uyan tüm anahtarları siler; böylece ekleme/güncelleme/silme işlemleri listeleri tazeler.
`MemoryCacheManager` yazdığı anahtarların bir kaydını tutar; pattern ile silme hem bellek hem Redis
sağlayıcısında aynı şekilde çalışır.

### Cache Aspect Kullanımı
**CacheAspect**'ler **Business -> Handlers -> <SınıfAdi> -> Queries** klasörü altında bulunan **Query** sınıfları içinde **Handle** metotları üzerinde **Attribute** olarak kullanılır.

![](./../../../../media/image45.png)

 Özellikle dönüş tipi ***IEnumerable*** ve alt tipleri (**List, Array vb.**) için kullanılması tavsiye edilir. 
 Kullanımı aşağıdaki görsel üzerinde gösterilmiştir.

![](./../../../../media/image46.png)

**CacheAspect** attribute içine parametre olarak **duration** isminde **int** bir değer alır. Bu değer ön tanımlı olarak 60 dakikadır. Üzerinde kullanıldığı metotun önem derecesine ve mimari tasarımın gerekliliklerine göre süre artıralabilir veya azaltılabilir.

> **Dikkat:** anahtar, HTTP context'inden değil isteğin özelliklerinden oluşturulur. Kullanıcıyı handler
> içinde çözen ve isteğinde kullanıcı kimliği bulunmayan bir query'ye `CacheAspect` koymayın — tüm
> çağıranlar ilk kullanıcının sonucunu alır. Bu tür veriyi kullanıcı bazında açıkça cache'leyin;
> `GetUserClaimsFromCacheQuery` `UserIdForClaim={userId}` anahtarını okur ve bu yüzden `[CacheAspect]`
> taşımaz.

### Cache Remove Aspect Kullanımı

**CacheRemoveAspect**'ler **Business -> Handlers -> <SınıfAdi> -> Commands** klasörü altında bulunan **Command** sınıfları içinde **Handle** metotları üzerinde **Attribute** olarak kullanılır.

![](./../../../../media/image47.png)

Bu metot içine **string** olarak ilgili sınıfın **"Get"** metodunlarını tarayacağını belirten bir **pattern** alır. Bu metotların cache üzerinde işaretli değerleri bulunur, silinir ve tekrar cache mekanizmasına eklenir. Böylelikle yeni eklenen, güncellenen ve silinen kayıtlara uygun şekilde tekrar cache yapılmış olur.

Pattern verilmezse aspect onu komut tipi adından türetir (`CreateProductCommandHandler` → `GetProduct`).

![](./../../../../media/image48.png)

**author:** Kerem VARIŞ
