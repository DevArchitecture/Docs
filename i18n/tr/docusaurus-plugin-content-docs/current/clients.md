---
id: clients
title: Yönetim İstemcileri
---

WebAPI dört bağımsız yönetim istemcisi ve bir Blazor Server sunucusu tarafından kullanılır. Hepsi aynı
sürümlenmiş API yüzeyiyle konuşur; bir istemcide olan özellik, sözleşmeye uyulduğu sürece diğerlerinde de
kullanılabilir.

## Hızlı referans

| Klasör | Teknoloji | Kurulum | Geliştirme | Adres | API kökü |
|--------|-----------|---------|------------|-------|----------|
| `clients/vue-admin` | Vue 3 + PrimeVue + Vite | `npm install` | `npm run dev` | `http://localhost:5174` | `src/config/modules.ts` |
| `clients/angular-admin` | Angular 19 + PrimeNG | `npm install` | `npm start` | `http://localhost:4200` | `src/environments/environment.ts` |
| `clients/react-admin` | React 19 + PrimeReact + Vite | `npm install` | `npm run dev` | `http://localhost:5173` | `src/config/modules.ts` |
| `clients/blazor-admin` | Blazor WebAssembly + Radzen | `dotnet restore` | `dotnet run --project ./clients/blazor-admin/Blazor.Admin.csproj` | konsolda yazar | `Services/ApiClient.cs` |
| `clients/blazor-admin-server` | WASM uygulamasının ASP.NET Core sunucusu | `dotnet restore` | `dotnet run --project ./clients/blazor-admin-server/Blazor.Admin.Server.csproj` | `https://localhost:7003` | WASM uygulamasına yönlenir |

Tüm istemciler varsayılan olarak **`https://localhost:5101/api/v1`** adresini kullanır. Önce API'yi
başlatın ([Web API Projesini Çalıştırma](runprojectwebapi)).

## Ortak davranış

- **Kimlik doğrulama:** giriş formu **`/api/v1/auth/login`** adresine gönderir, access ve refresh
  token'ları saklar, her isteğe `Authorization: Bearer <token>` ekler. Çıkışta
  **`/api/v1/auth/logout`** çağrılır ve token sunucu tarafında iptal edilir.
- **Token yenileme:** süresi dolan token'lar **`/api/v1/auth/refresh-token`** ile yenilenir; başarısız
  yenileme kullanıcıyı giriş sayfasına döndürür.
- **Sayfalama:** liste ekranları `PaginatedResult` yanıtlarını okur, tam liste gereken yerlerde
  (ilişki diyalogları) tüm sayfaları çeker. Bkz. [Sayfalama](pagination).
- **Tema:** Sakai tarzı kabuk zümrüt ana renk / slate nötr palet kullanır. Vue, Angular ve React karanlık
  modu **`devarch.darkMode`** anahtarıyla `localStorage`'da saklar.
- **Sözleşmeler:** paylaşılan istek/yanıt şekilleri `clients/contracts` altındadır.

## Vue — `clients/vue-admin`

PrimeVue + Aura temalı yönetim arayüzü.

```bash
cd clients/vue-admin
npm install
npm run dev      # Vite, port 5174
npm run build    # üretim derlemesi
```

## Angular — `clients/angular-admin`

PrimeNG + Aura temalı yönetim arayüzü; yeni Angular çalışmaları için önerilir.

```bash
cd clients/angular-admin
npm install
npm start          # ng serve --poll 1000, port 4200
npm run build
```

`UiPreparation/UI` eski Material Dashboard örneğidir. İkisi de varsayılan olarak 4200 portunu kullanır;
aynı anda çalıştırmayın (veya `--port` verin).

## React — `clients/react-admin`

Lara yeşil açık/koyu temalı PrimeReact yönetim arayüzü.

```bash
cd clients/react-admin
npm install
npm run dev      # Vite, port 5173
npm run build
npm run lint
```

## Blazor — `clients/blazor-admin` ve `clients/blazor-admin-server`

WASM istemcisi Radzen bileşenlerini kullanır. Yerel WASM/HTTPS kurulumu tarayıcıda sorun çıkarırsa aynı
uygulamayı ASP.NET Core üzerinden sunan server host'u çalıştırın.

```bash
dotnet run --project ./clients/blazor-admin/Blazor.Admin.csproj
dotnet run --project ./clients/blazor-admin-server/Blazor.Admin.Server.csproj
```

## UiPreparation örnekleri

| Proje | Not |
|-------|-----|
| `UiPreparation/UI` | Eski Angular Material dashboard. Node ≥ 20.11.1 ve npm ≥ 10.5.0 gerektirir. |
| `UiPreparation/FlutterUi/flutter_devarchitecture` | Flutter örneği (Bloc, Firebase). `flutter pub get` sonrası `flutter run`. |

İkisi de örnektir ve yeni özellik almaz.
