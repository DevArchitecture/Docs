---
id: newcomponentangular
title: Creating a Component (Angular)
---

`clients/angular-admin` is a standalone Angular 19 application. CRUD screens are not generated one by
one: a single `ResourcePageComponent` renders any module, driven by configuration. Adding a screen means
registering the module in three places.

## 1. Module definition

`src/app/core/api.service.ts` holds `CLIENT_MODULES`:

```ts
export const CLIENT_MODULES: ClientModule[] = [
  { key: "product", label: "Products", route: "/product", resourcePath: "/products" }
];
```

`resourcePath` is the API path relative to `/api/v1`; endpoints that return `PaginatedResult` are
handled by `getAllRows`.

## 2. Route

`src/app/app.routes.ts`:

```ts
{ path: "product", component: ResourcePageComponent, canActivate: [authGuard],
  data: { moduleKey: "product" } },
```

## 3. Menu labels

Sidebar labels resolve through `menu.<key>`. Add `menu.product` to the translation sources used by
`TranslationService` (`tr-TR` and `en-US`); the module `label` is only a fallback.

## 4. Custom behaviour

`ResourcePageComponent` switches on `moduleKey` for module-specific buttons — for example the user
claims, group claims and password actions shown for `user` and `group`. Guard them with
`canClaim("<CommandName>")` so the UI matches the API authorization:

```html
<button *ngIf="moduleKey === 'user' && canClaim('UpdateUserClaimCommand')" ...>
```

## 5. Verify

```bash
cd clients/angular-admin
npm start
npx ng test --watch=false
```

Log in, open the new route and confirm list, create, update and delete all hit the expected endpoints
([Pagination](pagination) explains the list response shape).

## Note on the Code Generator

The Visual Studio Code Generator's *Create Angular Files* command targets the legacy
`UiPreparation/UI` module structure (`admin-layout.module.ts`, `admin-layout.routing.ts`,
`sidebar.components.ts`). It does not apply to `clients/angular-admin`.

**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
