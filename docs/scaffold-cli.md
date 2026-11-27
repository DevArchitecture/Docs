---
id: scaffold-cli
title: CLI Scaffolding
---

`scripts/scaffold.sh` generates the same layer skeleton as the Visual Studio Code Generator, from a
terminal. It is useful on macOS/Linux and in CI, where the VS extension is not available.

## Usage

```bash
./scripts/scaffold.sh <EntityName> [Property:Type ...]
```

```bash
./scripts/scaffold.sh Product Name:string Price:decimal CategoryId:int
```

If no property is given, a single `Name:string` property is added. The primary key is always
`Id:int`.

## Generated files

| File | Content |
|------|---------|
| `Entities/Concrete/<Entity>.cs` | `IEntity` class with the given properties |
| `Core/Entities/Dtos/<Entity>Dto.cs` | matching DTO |
| `DataAccess/Abstract/I<Entity>Repository.cs` | `IEntityRepository<T>` interface |
| `Business/Handlers/<Entities>/Queries/` | query handlers |
| `Business/Handlers/<Entities>/Commands/` | command handlers |
| `WebAPI/Controllers/<Entities>Controller.cs` | CRUD controller |
| `Tests/Business/Handlers/<Entities>HandlerTests.cs` | handler test skeleton |

Plural folder names are derived with simple English rules (`Category` → `Categories`,
`Box` → `Boxes`, otherwise `+s`). Rename the folders if the plural is irregular.

## Notes

- Existing files are skipped, never overwritten, so the script is safe to re-run after adding a
  property by hand.
- Generated handlers follow the same CQRS, validation and caching patterns as the Code Generator
  output — review them before committing.
- After adding the entity, create a migration if you use a relational database
  (see [Migration Management](migration)) and register the repository in `Business/Startup.cs`.
