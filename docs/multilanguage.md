---
id: multilanguage
title: Multi-language Support
---
## Api Layer

**DevArchitecture** is an architecture that includes **Multi-Language** at its core. 
**Language** and **Translate** models in the **Core -> Entities -> Concrete** layer
form the infrastructure of multi-language translation and usage.

![](./../media/image86.png)

**English(en-US)** and **Turkish(tr-Tr)** languages are automatically added together with their language codes to the
**Languages** table created in the database with the first **migration** process. Also, some basic word translations
are added to the **Translates** table.

![](./../media/image87.png)

***Languages Table***

![](./../media/image88.png)

***Translate Table***

**Note: As can be seen in the screenshot above, the language codes entered in the Code field must be the same as the language codes in use**
**(*Web Browsers and operating systems*). Language codes are important to make the necessary mappings in AngularUI.**

Language-related **CRUD** operations are performed via the **LanguagesController**,
and translation-related CRUD operations are performed via the **TranslatesController**.

Translations of a language are obtained from **`GET /api/v1/translates/languages/{lang}`** on the **TranslatesController**.
It takes a language code (en-US, tr-TR, …) and returns a JSON object of **Key**/**Value** pairs.

Example request: **`https://localhost:5101/api/v1/translates/languages/en-US`**

Available language codes are listed by **`GET /api/v1/languages/codes`**.

![](./../media/image89.png)

## AngularUI

> This section describes the legacy `UiPreparation/UI` sample. The admin clients under `clients/` load
> the same translations from the API on startup, expose a language selector in the top bar, and default
> to **tr-TR**.

**AngularUI** uses the **ng-translate** library for language operations. **Turkish (tr-TR)** is assigned
as the default language in **AngularUI**. The default language is changed via **AppComponent**.

![](./../media/image90.png)

Data are exported to the ng-translate library in two different ways.
You can use ***https://github.com/ngx-translate/core*** to review this library in detail.

1. They are **Json** files defined as **static**. Here, **Json** files are created for each language and
values are written in (**Key**,**Value**) format. In **DevArchitecture**, **AngularUI**, there are **Json**
files under the **src/assets/i18n** file path. For each new language to be used, it is necessary
to create a **Json** file under the **i18n** folder.

![](./../media/image91.png)

**Json** Files Used in Language Translations

![](./../media/image92.png)

Example **Json** Format

2. Language translations are received via **API** as **Request/Response**.
**DevArchitecture** makes **AngularUI** language translations with this method.
Communication with the **API** is done through a class called **TranslationService**.

When the **AngularUI** project runs for the first time, the default language is **Turkish**,
so it brings **Turkish** translations from the **API**. (**/api/v1/translates/languages/tr-TR**)
If another language is selected on the **login** screen, translations of that language are retrieved
from the **API** and the translations related to the selected language are displayed on the screen until **Logout**.


**authors:** Kerem VARIŞ, Veli GÖRGÜLÜ
