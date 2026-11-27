---
id: setup
title: Installation and Development Requirements
---

## Developer Environment Preparation

**DevArchitecture** expects the following setups to exist for the developer environment.
The solution targets **.NET 10** and is developed with **Visual Studio 2022** (latest 17.x update)
or **JetBrains Rider**. **VsCode** works as well.

### Required

| Tool | Version / notes |
|------|-----------------|
| [.NET SDK](https://dotnet.microsoft.com/download) | **10.x** — pinned by `global.json` (`10.0.201`, `rollForward: latestFeature`) |
| Visual Studio 2022 / Rider / VS Code | Any editor that can build a `net10.0` solution |

### Optional — front-end clients

| Tool | Used for |
|------|----------|
| [Node.js](https://nodejs.org/) | **LTS**. Required by `clients/vue-admin`, `clients/angular-admin`, `clients/react-admin`, `UiPreparation/UI` and `e2e` |
| npm | Ships with Node; each client is installed with `npm install` |
| Angular CLI | Not required — `clients/angular-admin` uses the local `@angular/cli` from `node_modules` |
| [Flutter SDK](https://docs.flutter.dev/get-started/install) | `UiPreparation/FlutterUi` sample |

### Local HTTPS

The API and every JS client expect HTTPS at `https://localhost:5101`. Trust the development
certificate once per machine:

```bash
dotnet dev-certs https --trust
```

## Verify the environment

```bash
dotnet --version          # 10.0.x
dotnet build              # builds the whole solution
dotnet test               # runs backend tests
```

## Notes

- All NuGet versions are centralized in **`Directory.Packages.props`**. Add or bump a package
  there, not in individual `*.csproj` files.
- `WebAPI/appsettings.json` ships **without** a JWT signing key on purpose. Local development uses
  the sample key in `appsettings.Development.json`; every other environment must supply
  `TokenOptions__SecurityKey`. See [Security](security).
- If you only need the API, you do not need Node at all.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
