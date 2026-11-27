---
id: codegen
title: Code Generator
---

The **DevArchitecture Code Generator** is a Visual Studio extension that turns an entity class into a
complete vertical slice: entity, DTO, repository, CQRS handlers, validation rules, controller and a test
skeleton.

> The extension is Windows/Visual Studio only. The same output can be produced from a terminal with
> [`scripts/scaffold.sh`](scaffold-cli); see [CLI Scaffolding](scaffold-cli).

## Install

Install the extensions from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/search?term=devarchitecture&target=VS&category=All%20categories&vsVersion=&sortBy=Relevance)
while Visual Studio is closed. See [DevArchitecture Environment Setup](environmentsetup).

## Generate all layers

1. Create the entity under `Entities/Concrete` (implement `IEntity`, or inherit `DocumentDbEntity`).
2. Right-click the class → **DevArchitecture** → **Generate All Layers**.
3. Wait for the files to appear, then review the generated handlers and validation rules.

Requirements and the resulting file list are described in
[Creating a Module (RDBMS)](newmodulerdbms).

## Database First

The generator can also read an existing MsSql/PostgreSql schema and create the entity classes.
See [Project Development Approaches](developmentapproaches).

## Angular files

The **Create Angular Files** command targets the legacy `UiPreparation/UI` module structure. For the
current `clients/angular-admin` add the module configuration and route by hand — see
[Creating a Component (Angular)](newcomponentangular).
