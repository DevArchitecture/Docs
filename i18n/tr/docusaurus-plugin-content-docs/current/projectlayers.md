---
id: projectlayers
title: Mimari
---

Katmanlar arasındaki hiyerarşi ve iş akışı aşağıdaki sıradadır. Elle geliştirme yapılırken bu sıra
korunabilir. Ancak **DevArchitecture** geliştirici ekibi **DevArchitecture Code Generator**
(veya [`scripts/scaffold.sh`](scaffold-cli)) kullanılmasını önerir.

```
Entities  →  DataAccess  →  Business  →  WebAPI  →  clients/*
                              ↑
                            Tests
```

## Core

**DevArchitecture** altyapısının tüm çekirdek sistemlerini içerir.

Bu katman Cross Cutting Concern, Generic Repository, Jwt, Mail, RabbitMQ, Elastic Search, cache,
Hangfire zamanlayıcı ve sonuç tiplerini barındırır. AOP metotları ve/veya tek satır kodla hazır sunulan
yapıların bulunduğu katmandır.

Özel değişiklik beklenmez. **DevArchitecture** ekibi olarak gerekli güncellemeler ve ek geliştirmeler
sürekli yapılmaktadır. Ancak istenildiği gibi değiştirilmesinde sakınca yoktur. Proje ihtiyaçları için
kendiniz değiştirebilir veya bizimle iletişime geçebilirsiniz.

## Entities

Projenizin veritabanı varlıklarını temsil edeceğiniz katmandır. Bu katman, bu varlıkları ilişkisel
veritabanı veya doküman tabanlı veritabanı nesneleri olarak tanımladığınız katmandır.

- İlişkisel varlıklar **`IEntity`** uygular ve `Entities/Concrete` altında yer alır.
- Doküman tabanlı varlıklar **`DocumentDbEntity`** sınıfından türer.
- API ile paylaşılan DTO'lar `Core/Entities/Dtos` altındadır.

Bu katman bir projenin geliştirilmesinde ilk giriş noktasıdır. Tüm katmanlar burada oluşturulan bir
sınıf üzerinden şekillenir.

## DataAccess

Projenizin veri erişim katmanıdır. Veritabanı ilişkilerinin kurulduğu, Context'lerin belirlendiği ve
veritabanı erişim teknolojilerinin (EFCore, MongoDb vb.) kullanıldığı katmandır.

`ProjectDbContext`, `DataAccess/Concrete/EntityFramework/Contexts` altındadır; repository'ler ve
konfigürasyonlar yanında yer alır.

## Business

Projenizin tüm iş kurallarının yazılacağı ve entegrasyon mekanizmalarının yerleştirileceği katmandır.
***CQRS*** yaklaşımı sayesinde tüm kuralları esnek bir yapıda sunabilirsiniz. Servis sunumu monolitik
veya mikroservis mimarilerine uygun şekilde yapılabilir.

Handler'lar `Business/Handlers/<Entity>/{Commands,Queries}`, doğrulama kuralları `ValidationRules`,
harici servis adaptörleri `Business/Adapters` altındadır.

Autofac kaydı, ortama özel servis yapılandırması ve veritabanı seçimi `Business/Startup.cs` içinde yapılır.

## Tests

Projenizin test katmanıdır. Tüm iş kuralı testleri ilgili birimler altında burada yazılır.

| Klasör | İçerik |
|--------|--------|
| `Tests/Business` | handler ve servis testleri |
| `Tests/Core` | çekirdek yardımcılar, JWT doğrulama dahil |
| `Tests/WebAPI` | API entegrasyon testleri (sayfalama, token ömrü, iptal) |
| `Tests/Helpers` | token üreticileri, mock arayüzler, adaptörler |

Bkz. [Test Rutinleri](testroutines).

## WebAPI

Projenizin ön yüz çerçeveleriyle haberleşeceği API yüzey katmanıdır. Güvenlik mekanizmasıyla gelir.
**Auth** modülü metotları (`login`, `register`, `refresh-token`, …) dışında tüm API yüzeyi için giriş
yapmış kullanıcı bilgisi bekler.

- Sürümlenmiş rotalar: **`/api/v1/...`** (varsayılan 1.0, `x-dev-arch-version` başlığı desteklenir).
- `jti` iptali, istek sınırlama ve global hata yönetimi içeren JWT bearer kimlik doğrulaması.
- Production dışında (Development, Staging) Bearer yetkilendirmeli Swagger.
- Sağlık kontrolü için `/healthz`, Hangfire dashboard için `/jobs`.

***Kullanıcı Yönetimi, Çoklu Dil Desteği, Performans Metrikleri, Yetkilendirme Modülleri*** hazır gelir.

## clients

Yönetim ön yüzleri. .NET çözümünün parçası olmayan ayrı uygulamalardır:

| Klasör | Teknoloji |
|--------|-----------|
| `clients/vue-admin` | Vue 3 + PrimeVue + Vite |
| `clients/angular-admin` | Angular 19 + PrimeNG |
| `clients/react-admin` | React 19 + PrimeReact + Vite |
| `clients/blazor-admin` | Blazor WebAssembly + Radzen |
| `clients/blazor-admin-server` | WASM uygulamasının ASP.NET Core sunucusu |
| `clients/contracts` | paylaşılan istek/yanıt şekilleri |

Portlar ve komutlar için [Yönetim İstemcileri](clients).

## e2e

Çalışan WebAPI'ye karşı Vue, Angular ve React istemcileri için Playwright uçtan uca testleri.
Bkz. [Test Rutinleri](testroutines).

## UiPreparation (eski)

Orijinal *Angular* arayüzünün kurulumu için gerekli projedir. ***DevArchitecture*** projesinin
yeteneklerini görsel olarak sunmak ve geliştiricilere rehberlik etmek için kullanılmıştır. İçinde bir
**Flutter** örneği de bulunur.

***Not: Yeni Angular çalışmaları için `clients/angular-admin` tercih edin; `UiPreparation` opsiyoneldir.***

## Diğer klasörler

| Klasör | Amaç |
|--------|------|
| `scripts` | `scaffold.sh`, `smoke-webapi.sh`, `export-openapi.sh` |
| `docs` | geçiş notları, sayfalama örneği, yayın planları |
| `shared` | tüm projelerin paylaştığı analyzer kuralları |

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
