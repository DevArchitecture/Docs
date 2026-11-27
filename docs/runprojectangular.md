---
id: runprojectangular
title: Running The Angular Admin Client
---

Start the **WebAPI** first ([Running The Web API Project](runprojectwebapi)), then the Angular admin.
The client does not proxy requests — it calls **`https://localhost:5101/api/v1`** directly, so the API
must be running and its development certificate trusted.

```bash
cd clients/angular-admin
npm install
npm start        # ng serve --poll 1000
```

Open **http://localhost:4200**.

**Username:** `admin@adminmail.com`
**Password:** `Q1w212*_*`

The other clients use different ports; see [Admin Clients](clients).

> `UiPreparation/UI` (the legacy Material Dashboard sample) also uses port 4200. Stop one before
> starting the other, or pass `ng serve --port 4300`.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
