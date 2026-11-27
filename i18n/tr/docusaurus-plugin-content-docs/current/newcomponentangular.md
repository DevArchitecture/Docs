---
id: newcomponentangular
title: Bileşen Oluşturma (Angular)
---

`clients/angular-admin` standalone bir Angular 19 uygulamasıdır. CRUD ekranları tek tek üretilmez: tek bir
`ResourcePageComponent` konfigürasyonla sürülen her modülü render eder. Yeni ekran, modülün üç yerde
kaydedilmesi demektir.

## 1. Modül tanımı

`src/app/core/api.service.ts` içindeki `CLIENT_MODULES`:

```ts
export const CLIENT_MODULES: ClientModule[] = [
  { key: "product", label: "Products", route: "/product", resourcePath: "/products" }
];
```

`resourcePath`, `/api/v1` sonrası API yoludur; `PaginatedResult` döndüren uç noktalar `getAllRows`
tarafından işlenir.

## 2. Rota

`src/app/app.routes.ts`:

```ts
{ path: "product", component: ResourcePageComponent, canActivate: [authGuard],
  data: { moduleKey: "product" } },
```

## 3. Menü etiketleri

Kenar çubuğu etiketleri `menu.<key>` üzerinden çözülür. `TranslationService`'in kullandığı çeviri
kaynaklarına (`tr-TR` ve `en-US`) `menu.product` anahtarını ekleyin; modüldeki `label` yalnızca yedektir.

## 4. Özel davranış

`ResourcePageComponent`, modüle özel düğmeler için `moduleKey` üzerinden dallanır — örneğin `user` ve
`group` için gösterilen kullanıcı claim, grup claim ve şifre işlemleri. Arayüzün API yetkisiyle
uyuşması için `canClaim("<CommandName>")` ile koruyun:

```html
<button *ngIf="moduleKey === 'user' && canClaim('UpdateUserClaimCommand')" ...>
```

## 5. Doğrulama

```bash
cd clients/angular-admin
npm start
npx ng test --watch=false
```

Giriş yapıp yeni rotayı açın; liste, ekleme, güncelleme ve silme işlemlerinin beklenen uç noktalara
gittiğini doğrulayın ([Sayfalama](pagination) yanıt şeklini açıklar).

## Code Generator notu

Visual Studio Code Generator'ın *Create Angular Files* komutu eski `UiPreparation/UI` modül yapısını
(`admin-layout.module.ts`, `admin-layout.routing.ts`, `sidebar.components.ts`) hedefler.
`clients/angular-admin` için geçerli değildir.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
