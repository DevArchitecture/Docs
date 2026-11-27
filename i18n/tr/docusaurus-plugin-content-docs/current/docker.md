---
id: docker
title: Docker ve CI
---

## Container imajı

`WebAPI/Dockerfile` bir **.NET 10** çalışma imajı üretir:

| Aşama | Temel imaj |
|-------|-----------|
| `base` | `mcr.microsoft.com/dotnet/aspnet:10.0` |
| `build` | `mcr.microsoft.com/dotnet/sdk:10.0` |
| `final` | `base`, **8080** portunu dinler, `ASPNETCORE_ENVIRONMENT=Docker` |

Depo kökünden derleyip çalıştırın:

```bash
docker build -t devarchitecture-webapi -f WebAPI/Dockerfile .
docker run -p 18080:8080 \
  -e TokenOptions__SecurityKey="$(openssl rand -base64 32)" \
  devarchitecture-webapi
```

Container `appsettings.Docker.json` dosyasını kullanır; bu dosya Development ile aynı servisleri
kaydeder (bellek içi EF, harici veritabanı yok) ve **JWT anahtarı içermez**. Anahtar çalışma anında
verilmezse API başlangıçta durur. Bkz. [Güvenlik](security).

Smoke testi:

```bash
curl http://127.0.0.1:18080/healthz
```

## Health uç noktaları

| Uç nokta | Amaç |
|----------|------|
| `/healthz` | Canlılık/hazırlık; Docker ve CI kullanır. Her zaman HTTP 200 ve sonuç gövdesi döner |
| `/health` | Aynı kontroller, harici izleme için |

## CI iş akışları

| İş akışı | Yaptığı iş |
|----------|------------|
| `ci.yml` | restore, güvenlik açığı taraması, Release derleme, testler, Docker imajı + `/healthz` smoke |
| `integration-tests.yml` | API entegrasyon testleri |
| `clients-ui.yml` | JS istemcilerinin install/build/lint adımları |
| `e2e.yml` | Vue, Angular ve React için Playwright E2E; API'yi başlatır ve veri ekler |
| `codeql.yml` | statik analiz |
| `changelog.yml` | `CHANGELOG.md` dosyasını git-cliff ile yeniden üretir |
| `nuget-release.yml` | sürümde paketleri paketleyip yayınlar |
| `pages.yml` | yer tutucu — bu depodan statik site yayınlanmaz |

Tüm iş akışları **.NET 10** kullanır. Docker smoke işi, depoda anahtar saklamak yerine geçici bir
imzalama anahtarı üretir.

## Yayın materyali

Dağıtım kontrol listesi, ortam matrisi ve geri alma planı ana depoda `docs/release/` altındadır:

- `docs/release/environment-matrix.md`
- `docs/release/release-checklist.md`
- `docs/release/rollback-playbook.md`

IIS ve Azure App Service yayını için [Proje Yayınlama (IIS)](projectrelease) ve
[Proje Yayınlama (Azure)](projectreleaseazure) sayfalarına bakın.
