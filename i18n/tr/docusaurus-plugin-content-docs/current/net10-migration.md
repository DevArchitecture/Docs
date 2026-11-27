---
id: net10-migration
title: .NET 10 Geçişi
---

**1.0.0** sürümü tüm çözümü **`net10.0`** hedefine taşıdı. Bu sayfa geliştiriciler ve operasyon ekipleri
için değişiklikleri listeler; Microsoft'un platform sürüm notlarının yerini tutmaz.

## Kimler etkilenir

| Alan | Etki |
|------|------|
| Backend ve kütüphaneler | tüm `*.csproj` dosyaları `net10.0` hedefler; eski SDK'lar derleyemez |
| Testler | `Tests` projesi `net10.0` hedefler |
| Blazor | `clients/blazor-admin` ve `clients/blazor-admin-server` `net10.0` hedefler |
| Araçlar | `global.json` SDK'yı sabitler |
| NuGet | `Directory.Packages.props` ile merkezi paket yönetimi |
| JS istemcileri | Node.js LTS; çerçeve yükseltmesinden bağımsız |

`net7.0` / `net8.0` / `net9.0` kullanan türev projeler hedef çerçeveyi güncellemelidir.

## SDK

- Her makineye ve CI ajanına **.NET SDK 10.x** kurun.
- `global.json`, `10.0.201` sürümünü `rollForward: latestFeature` ile sabitler.
- Barındırma (IIS, Kestrel, container) .NET 10 çalışma zamanı kullanmalıdır.

## Hedef çerçeve

```xml
<TargetFramework>net10.0</TargetFramework>
```

Bu projeleri kütüphane olarak tüketenler `net10.0` veya uyumlu bir TFM'e geçmelidir.

## Merkezi paket yönetimi

- `Directory.Packages.props` her paket için tek sürüm tanımlar.
- Merkezi yönetilen paketlerde `*.csproj` içindeki `PackageReference` **sürüm içermez**.
- Sürüm ekleme/yükseltme yalnızca `Directory.Packages.props` içinde yapılır.
- `NuGet.config` beslemeleri tanımlar; kurumsal ortamlar bunları aynalamalı veya izin listesine almalıdır.

Hizalanan paketler: `Microsoft.AspNetCore.Authentication.JwtBearer` **10.x**,
`Microsoft.EntityFrameworkCore.*` **10.x**, `Microsoft.AspNetCore.Components.WebAssembly*` **10.x**.

## WebAPI ve barındırma

- `launchSettings.json` profilleri (`Dev_Development`, `Dev_Staging`, `Dev_Production`) HTTP **5100** ve
  HTTPS **5101** portlarını kullanır.
- `WebAPI/Dockerfile` .NET 10 imajlarını hedefler; yükseltmeden sonra imajları yeniden üretin.
- Ortama özel yapılandırmayı (bağlantı dizeleri, sırlar) yeni çalışma zamanında yeniden doğrulayın.

## İstemciler

| İstemci | Not |
|---------|-----|
| Vue / Angular / React | Node.js LTS ve her uygulama için `npm install` |
| Blazor WASM + Server | .NET 10 SDK; Radzen ve WASM paketleri `Directory.Packages.props` içinden gelir |

Varsayılan API kökü `https://localhost:5101/api/v1` olarak kalır.

## CI

`.github/workflows/` altındaki iş akışları .NET 10 setup action veya container kullanmalıdır. `8.x` veya
`9.x`'e sabitlenmiş hatlar derlenmez.

## Kontrol listesi

- [ ] .NET SDK 10.x kurun; `dotnet --version` 10.x göstermeli
- [ ] Depo kökünde `dotnet restore`
- [ ] Tüm çözümü `dotnet build` ile derleyin
- [ ] `Tests` projesini `dotnet test` ile çalıştırın
- [ ] WebAPI'yi çalıştırıp Swagger ve kimlik doğrulamayı deneyin
- [ ] `clients/` altındaki her istemciyi derleyip çalıştırın
- [ ] Dockerfile ve dağıtım imajlarını güncelleyin
- [ ] CI matrislerini SDK 10.x'e çekin

## Geri alma

Geçişten önceki bir branch veya tag'i saklayın. Geri dönüş o birleştirmeyi geri almak demektir; `net10.0`
projeleri eski paket kilitleriyle karıştırmak desteklenmez.

Belgenin tamamı ana depoda: `docs/BREAKING-CHANGES-NET10.md`
(Türkçe: `docs/BREAKING-CHANGES-NET10.tr.md`).
