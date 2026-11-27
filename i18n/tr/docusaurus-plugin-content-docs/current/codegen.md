---
id: codegen
title: Code Generator
---

**DevArchitecture Code Generator** bir Visual Studio eklentisidir ve bir entity sınıfından tam bir dikey
dilim üretir: entity, DTO, repository, CQRS handler'ları, doğrulama kuralları, controller ve test iskeleti.

> Eklenti yalnızca Windows/Visual Studio içindir. Aynı çıktı terminalden
> [`scripts/scaffold.sh`](scaffold-cli) ile de üretilebilir; bkz. [CLI ile İskelet Üretimi](scaffold-cli).

## Kurulum

Eklentileri Visual Studio kapalıyken
[Visual Studio Marketplace](https://marketplace.visualstudio.com/search?term=devarchitecture&target=VS&category=All%20categories&vsVersion=&sortBy=Relevance)
adresinden kurun. Bkz. [DevArchitecture Ortam Kurulumu](environmentsetup).

## Tüm katmanları üretme

1. Entity'yi `Entities/Concrete` altında oluşturun (`IEntity` uygulayın veya `DocumentDbEntity`'den türetin).
2. Sınıfa sağ tıklayın → **DevArchitecture** → **Generate All Layers**.
3. Dosyalar oluşana kadar bekleyin, ardından üretilen handler ve doğrulama kurallarını gözden geçirin.

Gereksinimler ve oluşan dosya listesi
[Modül Oluşturma (RDBMS)](newmodulerdbms) sayfasındadır.

## Database First

Üretici, mevcut bir MsSql/PostgreSql şemasını okuyup entity sınıflarını da oluşturabilir.
Bkz. [Proje Geliştirme Yaklaşımları](developmentapproaches).

## Angular dosyaları

**Create Angular Files** komutu eski `UiPreparation/UI` modül yapısını hedefler. Güncel
`clients/angular-admin` için modül yapılandırmasını ve rotayı elle ekleyin — bkz.
[Bileşen Oluşturma (Angular)](newcomponentangular).
