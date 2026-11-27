---
id: security
title: Güvenlik — JWT, istek sınırlama ve token iptali
---

## JWT imzalama anahtarı

API, güvensiz imzalama yapılandırmasıyla başlamayı reddeder.

- `WebAPI/appsettings.json` **anahtarsız** gelir (`TokenOptions:SecurityKey` boş).
- `Core/Utilities/Security/Jwt/TokenOptionsValidator.cs`, anahtar yoksa veya **32 byte (256 bit)**'tan
  kısaysa başlangıçta hata fırlatır.
- Bu depoda daha önce yayınlanmış anahtarlar `Development` dışındaki tüm ortamlarda reddedilir.
- `appsettings.Development.json` herkese açık bir örnek anahtar içerir — yalnızca yerel geliştirme için.
- `appsettings.Docker.json` anahtarsız gelir; container'a çalışma anında verilmelidir.

Anahtarı yapılandırma üzerinden sağlayın. Asla commit etmeyin:

```bash
export TokenOptions__SecurityKey="$(openssl rand -base64 32)"
dotnet watch run --project ./WebAPI/WebAPI.csproj
```

```bash
docker run -e ASPNETCORE_ENVIRONMENT=Production \
           -e TokenOptions__SecurityKey="<your-secret>" ...
```

Bir dağıtım burada yayınlanmış bir anahtar kullandıysa ele geçirilmiş sayın ve değiştirin.

## Token ömrü

`TokenOptions:AccessTokenExpiration` **dakika** cinsindendir (varsayılan **10**). Normal `exp` kontrolüne
ek olarak JWT bearer handler, son kullanma zamanı `AccessTokenExpiration + 1 dakika`'dan daha ileride olan
token'ları reddeder; böylece uzun ömürlü sahte token'lar kabul edilmez.

| Claim | Amaç |
|-------|------|
| `jti` | benzersiz token kimliği — iptal için zorunlu |
| `nameidentifier` | kullanıcı kimliği |
| unique name identifier | vatandaşlık numarası (yalnızca 0'dan büyükse) |
| `name` | kullanıcı adı soyadı |
| `role` | kimlik doğrulama sağlayıcı tipi |

İşlem claim'leri (komut, sorgu, ekran) token içinde taşınmaz; secured-operation aspect'i bunları her
istekte kontrol eder.

## Token iptali

- Her access token **`jti`** claim'i taşır; taşımayan token'lar reddedilir.
- `POST /api/v1/auth/logout`, çağıranın `jti` değerini token süresi dolana kadar `ICacheManager`'da
  saklar ve kayıtlı refresh token'ı temizler.
- Varsayılan bellek içi cache, yeniden başlatmada iptal durumunu unutur ve örnekler arasında paylaşılmaz.
  Çok örnekli dağıtımlarda Redis cache yapılandırın:

```json
"CacheOptions": {
  "Host": "localhost",
  "Port": 6379,
  "Password": "",
  "Database": 0
}
```

ve `Core/DependencyResolvers/CoreModule.cs` içinde `RedisCacheManager` kaydedin (varsayılan
`MemoryCacheManager`).

## İstek sınırlama (rate limiting)

`appsettings.json` içindeki `RateLimiting` bölümüyle yapılandırılır ve controller action'larında
`[EnableRateLimiting("read" | "crud" | "auth")]` ile uygulanır.

| Politika | Varsayılan limit | Pencere | Kullanıldığı yer |
|----------|------------------|---------|------------------|
| `auth` | 10 istek | 1 dakika | login, refresh-token, verify |
| `crud` | 100 istek | 1 dakika | ekleme / güncelleme / silme; register ve şifre değişiklikleri dahil |
| `read` | 200 istek | 1 dakika | listeleme / getirme |

Reddedilen istekler **HTTP 429** ve şu JSON gövdesiyle döner:

```json
{ "statusCode": 429, "message": "Too many requests. Please try again later.", "retryAfter": 60 }
```

## CORS

`AllowOrigin` politikası şu an tüm origin, metot ve başlıklara izin verir — birden çok istemci portuyla
yerel geliştirme için pratiktir. API'yi dışarı açmadan önce daraltın.

## Diğer varsayılanlar

- **API sürümleme:** varsayılan sürüm **1.0**; rotadan (`/api/v1/...`) veya
  **`x-dev-arch-version`** başlığından okunur.
- **Swagger:** Production dışında (Development, Staging) `/swagger`; **Authorize** düğmesine Bearer token girin.
- **Global hata yönetimi:** işlenmeyen hatalar `GlobalExceptionMiddleware` ile JSON hataya çevrilir.
- **Health check:** `/healthz` (ve `/health`) veritabanı ve Hangfire kontrollerini içerir.

## Regresyon testleri

| Test | Dosya |
|------|-------|
| Anahtar doğrulama | `Tests/Core/Security/Jwt/TokenOptionsValidatorTests.cs` |
| Sahte token ömrü | `Tests/WebAPI/ForgedTokenLifetimeTests.cs` |
| Token iptali | `Tests/WebAPI/TokenRevocationTests.cs` |
