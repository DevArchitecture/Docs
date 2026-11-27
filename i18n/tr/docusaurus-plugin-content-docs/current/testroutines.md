---
id: testroutines
title: Test Rutinleri
---

## Test projeleri

**DevArchitecture** birim, handler ve API entegrasyon testlerini kapsayan bir test projesiyle birlikte
gelir; ayrıca JS istemcileri için Playwright E2E testleri içerir.

| Katman | Çerçeve | Komut |
|--------|---------|-------|
| Backend birim / handler / API | NUnit + WebApplicationFactory | `dotnet test` |
| Yalnızca API | WebApplicationFactory | `dotnet test --filter "FullyQualifiedName~WebAPI"` |
| Vue birim | Vitest | `cd clients/vue-admin && npx vitest run` |
| React birim | Vitest | `cd clients/react-admin && npx vitest run` |
| Angular birim | Jasmine / Karma | `cd clients/angular-admin && npx ng test --watch=false` |
| E2E (Vue, Angular, React) | Playwright | `cd e2e && npm test` |

## Backend yerleşimi

```
Tests/
  Business/       handler, servis ve adaptör testleri
  Core/           çekirdek yardımcılar (JWT anahtar doğrulama, uzantılar)
  WebAPI/         entegrasyon testleri (sayfalama, token ömrü, iptal)
  Helpers/        token üreticileri, mock arayüzler, test adaptörleri
```

Handler'lar doğrudan MediatR üzerinden test edilir. Tipik bir test, handler'ı mock repository'lerle
kurar, bir komut/sorgu gönderir ve `IDataResult` sonucunu doğrular:

```csharp
[Test]
public async Task Create_ReturnsSuccess_WhenRequestIsValid()
{
    var handler = new CreateProductCommandHandler(_repositoryMock.Object, _mapper);
    var result = await handler.Handle(new CreateProductCommand { Name = "Pen" }, default);
    Assert.That(result.Success, Is.True);
}
```

## E2E testleri

`e2e/` Playwright'ı page object ve fixture'larla kullanır. Yapılandırma WebAPI'yi Development modunda
(EF InMemory, **5101** üzerinde HTTPS) başlatır, ilişki diyaloglarının seçim yapabilmesi için bir grup
ekler ve üç JS istemcisini çalıştırır. CI'da iş akışı tarayıcıları kurar ve güvenilmeyen geliştirme
sertifikasını kabul eder.

```bash
cd e2e
npm install
npx playwright install
npm test
```

## CI

`ci.yml`; restore, güvenlik açığı taraması, Release derleme ve `dotnet test` adımlarını Docker imajından
önce çalıştırır. E2E ayrı bir `e2e.yml` iş akışında çalışır. Bkz. [Docker ve CI](docker).

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
