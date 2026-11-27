---
id: runprojectangular
title: Angular Yönetim İstemcisini Çalıştırma
---

Önce **WebAPI**'yi başlatın ([Web API Projesini Çalıştırma](runprojectwebapi)), sonra Angular istemcisini.
İstemci istekleri proxy'lemez; doğrudan **`https://localhost:5101/api/v1`** adresine gider. Bu yüzden API
çalışıyor olmalı ve geliştirme sertifikası güvenilir olmalıdır.

```bash
cd clients/angular-admin
npm install
npm start        # ng serve --poll 1000
```

**http://localhost:4200** adresini açın.

**Kullanıcı adı:** `admin@adminmail.com`
**Şifre:** `Q1w212*_*`

Diğer istemciler farklı portlar kullanır; bkz. [Yönetim İstemcileri](clients).

> `UiPreparation/UI` (eski Material Dashboard örneği) de 4200 portunu kullanır. Birini durdurun veya
> `ng serve --port 4300` ile başlatın.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
