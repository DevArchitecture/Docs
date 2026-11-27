---
id: getstarted
title: Başlarken
author: Kerem VARIŞ
hide_table_of_contents: true
slug: /
---

**DevArchitecture** ***Açık Kaynak Kodlu*** bir yazılımdır. Yazılım yaşam
döngüsü boyunca ***Açık Kaynak Kod*** desteğiyle devam edecektir.

**DevArchitecture** **CQRS** (*Command Query Responsibility Segregation*)
ve **AOP** (*Aspect Oriented Programming*) yaklaşımını benimseyen,
**SOLID** prensiplerini ve **Temiz Mimari** yöntemlerini odağında
bulunduran, modüler **PnP** (*Plug and Play*) mimarisine uygun hızlı
yazılım geliştirme alt yapısıdır.

**DevArchitecture**, güçlü ve esnek mimarisi bakımından bireysel,
küçük-orta ölçekli yazılım evleri ve kurumsal yazılım takımları için
uygun bir yazılım geliştirme alt yapısıdır.

## Neler var

| | |
|---|---|
| **Backend** | **.NET 10** (`net10.0`), ASP.NET Core Web API, Entity Framework Core, Autofac, MediatR |
| **API yüzeyi** | **`/api/v1`** altında sürümlenmiş REST (`x-dev-arch-version` başlığı desteklenir), JWT yetkilendirmeli Swagger |
| **Veritabanları** | **InMemoryDb** (geliştirme), **PostgreSql**, **MsSql**, **MongoDB** |
| **Yönetim istemcileri** | **Vue 3**, **Angular 19**, **React 19**, **Blazor WebAssembly** + Blazor Server host (bkz. [Yönetim İstemcileri](clients)) |
| **Örnekler** | `UiPreparation/` altında eski Angular Material dashboard ve Flutter örneği |
| **Kesişen konular** | Cache, log, transaction, validation aspect'leri; çoklu dil; RabbitMQ; ElasticSearch; Hangfire işleri; istek sınırlama |
| **Araçlar** | Visual Studio Code Generator, `scripts/scaffold.sh` CLI, Playwright E2E, GitHub Actions CI |

Tek satırlık bir konfigürasyon değişimi ile veri tabanı alt yapısı geçişi sağlanabilir.

Gelişmiş bir **Kullanıcı Yönetimi** ve **Çoklu Dil Desteği** ile
birlikte gelir. Kullanıcılar; ***kişi, komut, sorgu, grup ve ekran bazlı***
olarak ***yetkilendirilebilir***. Kurumsal ve bireysel projelerde sorunsuz bir
şekilde güvenlik alt yapısını kullanabilirsiniz.

**DevArchitecture** **Code Generator** ile sadece veri tabanını temsil
eden sınıfı yazar ve bütün katmanlar için üretilen kodlarla anında
sisteminizi görsel olarak gösterebilir durumda olursunuz. Aynı işi terminalden
[`scripts/scaffold.sh`](scaffold-cli) ile de yapabilirsiniz.

## Sonraki adımlar

1. [Kurulum ve Geliştirme Gereksinimleri](setup)
2. [Yeni Proje Oluşturma](newproject)
3. [Web API Projesini Çalıştırma](runprojectwebapi)
4. [Yönetim İstemcileri](clients)
5. [Güvenlik: JWT, istek sınırlama ve token iptali](security)

**author:** Kerem VARIŞ
