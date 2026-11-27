---
id: testroutines
title: Test Routines
---

## Test projects

**DevArchitecture** ships a test project covering unit, handler and API integration tests, plus
Playwright E2E tests for the JS clients.

| Layer | Framework | Command |
|-------|-----------|---------|
| Backend unit / handlers / API | NUnit + WebApplicationFactory | `dotnet test` |
| Backend API only | WebApplicationFactory | `dotnet test --filter "FullyQualifiedName~WebAPI"` |
| Vue unit | Vitest | `cd clients/vue-admin && npx vitest run` |
| React unit | Vitest | `cd clients/react-admin && npx vitest run` |
| Angular unit | Jasmine / Karma | `cd clients/angular-admin && npx ng test --watch=false` |
| E2E (Vue, Angular, React) | Playwright | `cd e2e && npm test` |

## Backend layout

```
Tests/
  Business/       handler, service and adapter tests
  Core/           core utilities (JWT key validation, extensions)
  WebAPI/         integration tests (pagination, token lifetime, revocation)
  Helpers/        token builders, mock interfaces, test adapters
```

Handlers are tested directly through MediatR. A typical test builds the handler with mocked
repositories, sends a command/query and asserts the `IDataResult`:

```csharp
[Test]
public async Task Create_ReturnsSuccess_WhenRequestIsValid()
{
    var handler = new CreateProductCommandHandler(_repositoryMock.Object, _mapper);
    var result = await handler.Handle(new CreateProductCommand { Name = "Pen" }, default);
    Assert.That(result.Success, Is.True);
}
```

## E2E tests

`e2e/` uses Playwright with page objects and fixtures. The config starts the WebAPI in Development
(EF InMemory, HTTPS on **5101**), seeds a group so relation dialogs have data, and runs the three
JS clients. In CI the workflow installs browsers and accepts the untrusted dev certificate.

```bash
cd e2e
npm install
npx playwright install
npm test
```

## CI

`ci.yml` runs restore, a vulnerable-package scan, a Release build and `dotnet test` before building the
Docker image. E2E runs in its own `e2e.yml` workflow. See [Docker and CI](docker).

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
