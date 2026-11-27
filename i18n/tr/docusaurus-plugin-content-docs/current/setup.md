---
id: setup
title: Kurulum ve Geliştirme Gereksinimleri
---

## Geliştirici Ortam Hazırlığı

**DevArchitecture,** geliştirici ortamı için aşağıdaki kurulumların var
olmasını bekler. Çözüm **.NET 10** hedefler ve **Visual Studio 2022** (güncel 17.x sürümü)
veya **JetBrains Rider** ile geliştirilir. **VsCode** da kullanılabilir.

### Zorunlu

| Araç | Sürüm / not |
|------|-------------|
| [.NET SDK](https://dotnet.microsoft.com/download) | **10.x** — `global.json` sabitler (`10.0.201`, `rollForward: latestFeature`) |
| Visual Studio 2022 / Rider / VS Code | `net10.0` çözümünü derleyebilen herhangi bir editör |

### Opsiyonel — ön yüz istemcileri

| Araç | Kullanıldığı yer |
|------|------------------|
| [Node.js](https://nodejs.org/) | **LTS**. `clients/vue-admin`, `clients/angular-admin`, `clients/react-admin`, `UiPreparation/UI` ve `e2e` için gerekir |
| npm | Node ile gelir; her istemci `npm install` ile kurulur |
| Angular CLI | Gerekmez — `clients/angular-admin` yerel `@angular/cli` kullanır |
| [Flutter SDK](https://docs.flutter.dev/get-started/install) | `UiPreparation/FlutterUi` örneği |

### Yerel HTTPS

API ve tüm JS istemcileri `https://localhost:5101` adresini bekler. Geliştirme sertifikasını makine
başına bir kez güvenilir hale getirin:

```bash
dotnet dev-certs https --trust
```

## Ortamı doğrulama

```bash
dotnet --version          # 10.0.x
dotnet build              # tüm çözümü derler
dotnet test               # backend testlerini çalıştırır
```

## Notlar

- Tüm NuGet sürümleri **`Directory.Packages.props`** dosyasında merkezidir. Paket ekleyin veya
  yükseltin derken tek tek `*.csproj` dosyalarına değil buraya yazın.
- `WebAPI/appsettings.json` bilerek **JWT imzalama anahtarı içermez**. Yerel geliştirme
  `appsettings.Development.json` içindeki örnek anahtarı kullanır; diğer tüm ortamlar
  `TokenOptions__SecurityKey` sağlamalıdır. Bkz. [Güvenlik](security).
- Yalnızca API'ye ihtiyacınız varsa Node kurmanız gerekmez.

**author:** Kerem VARIŞ
