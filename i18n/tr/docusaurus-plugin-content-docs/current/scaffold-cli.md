---
id: scaffold-cli
title: CLI ile İskelet Üretimi
---

`scripts/scaffold.sh`, Visual Studio Code Generator'ın ürettiği katman iskeletini terminalden üretir.
VS eklentisinin bulunmadığı macOS/Linux ve CI ortamlarında kullanışlıdır.

## Kullanım

```bash
./scripts/scaffold.sh <EntityName> [Property:Type ...]
```

```bash
./scripts/scaffold.sh Product Name:string Price:decimal CategoryId:int
```

Özellik verilmezse tek bir `Name:string` alanı eklenir. Birincil anahtar her zaman `Id:int`'tir.

## Üretilen dosyalar

| Dosya | İçerik |
|-------|--------|
| `Entities/Concrete/<Entity>.cs` | verilen özelliklerle `IEntity` sınıfı |
| `Core/Entities/Dtos/<Entity>Dto.cs` | eşleşen DTO |
| `DataAccess/Abstract/I<Entity>Repository.cs` | `IEntityRepository<T>` arayüzü |
| `Business/Handlers/<Entities>/Queries/` | sorgu handler'ları |
| `Business/Handlers/<Entities>/Commands/` | komut handler'ları |
| `WebAPI/Controllers/<Entities>Controller.cs` | CRUD controller |
| `Tests/Business/Handlers/<Entities>HandlerTests.cs` | handler test iskeleti |

Çoğul klasör adları basit İngilizce kurallarla üretilir (`Category` → `Categories`,
`Box` → `Boxes`, diğerleri `+s`). Düzensiz çoğullarda klasörleri elle yeniden adlandırın.

## Notlar

- Var olan dosyalar atlanır, asla üzerine yazılmaz; elle özellik ekledikten sonra betiği yeniden
  çalıştırmak güvenlidir.
- Üretilen handler'lar Code Generator ile aynı CQRS, doğrulama ve cache kalıplarını izler — commit
  öncesi gözden geçirin.
- İlişkisel veritabanı kullanıyorsanız migration oluşturun (bkz. [Migration Yönetimi](migration)) ve
  repository'yi `Business/Startup.cs` içinde kaydedin.
