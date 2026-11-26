# Architektúra és modulok

*🇩🇪 [Deutsch](Architektur-und-Module) · 🇬🇧 [English](Architecture-and-Modules-en) · 🇫🇷 [Français](Architecture-and-Modules-fr) · 🇳🇱 [Nederlands](Architecture-and-Modules-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](Architecture-and-Modules-et)*

## A kód felépítése

```
server/
  index.js          — Express app setup, router mounts
  auth.js           — JWT auth, RBAC ranks, session
  routes/            — 39 Express route modules (one per domain)
  db/                 — Data stores (jsonStore / sqliteStore / orgSettingsStore / …)
  ai/                 — AI client (Ollama or OpenAI-compatible), semantic search, drafts
  sso/                — OpenID Connect and LDAP sign-in (1.85, beta)
  api/                — API tokens and webhooks (1.85, beta)
  audit/              — evidence protection: audit chain, seals, verification (1.85, beta)
  integrations/       — NetBox asset sync (1.85, beta)
  catalogs/           — built-in control catalogues as JSON packs (1.85, beta)
  reports.js          — Report generation logic
ui/
  index.html          — SPA shell (Atlassian Dark Theme)
  app.js              — all render functions, ~20,600 lines vanilla JS
  style.css           — CSS variables, dark theme
data/                 — JSON files / SQLite DB (gitignored)
docs/
  ISMS-build-documentation.md  — full architecture reference
  architecture/                — C4 diagrams, data model, OpenAPI 3.0.3 spec
tests/                 — Jest + Supertest + headless Chrome (about 2,150 tests in 180 suites)
```

- **Hitelesítés:** JWT-süti (`sm_session`), bcrypt jelszavak, TOTP 2FA (szervezet-szinten
  kötelezővé tehető)
- **RBAC:** `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Adattárolás:** JSON-fájlok (alapértelmezett/demó) vagy SQLite/MariaDB/PostgreSQL a Knexen
  keresztül
- **MI:** opcionális helyi Ollama (nomic-embed-text); a kulcsszavas keresés mindig elérhető
  tartalékként
- **Auditnapló:** minden létrehozási, módosítási, törlési és bejelentkezési művelet rögzítésre kerül,
  szűrhető és exportálható
- **Újdonság az 1.85-ben (béta):** egyszeri bejelentkezés (OIDC) és LDAP/AD, MI Ollamán vagy
  OpenAI-kompatibilis szerveren keresztül, auditnapló opcionálisan manipulációt felismerő HMAC-láncként

A C4-diagramokért, a teljes adatmodellért és az OpenAPI 3.0.3 leírásért (mintegy 300 művelet) lásd a tárolóban
a [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture)
mappát.

## A modulok áttekintése

| Modul | Leírás | Szabványok |
|---|---|---|
| **Szabályzatkezelés** | Sablonok CRUD-ja, verziókezelés, életciklus (tervezet → felülvizsgálat → jóváhagyott → archivált), tárhierarchia, mellékletek | ISO 27001 §5 |
| **Alkalmazhatósági nyilatkozat (SoA)** | 147 beépített intézkedés 5 keretrendszerben (BSI IT-Grundschutz, EU NIS2, EUCS, EU MI-rendelet, CRA), továbbá az Ön által importált ISO 27001 / 9000 / 9001 intézkedések (soha nem mellékeljük); az 1.85-tel (béta) hat további katalógus 1988 intézkedéssel — összesen 15 keretrendszer és több mint 2100 mellékelt intézkedés; közvetlen szerkesztés, hiányelemzés, keresztleképezés | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
| **Intézkedésnyilvántartás** | Egyetlen nyilvántartás a kockázatkezelésekhez, a megállapítások nyomán hozott lépésekhez, az irányítási intézkedésekhez és a TOM-okhoz — felelős, határidő, állapot, bizonyíték; hozzárendelhető SoA-intézkedésekhez, megállapításokhoz és kockázatokhoz; a korábbi adatok frissítéskor átvételre kerülnek | ISO 27001 §6.1.3 / GDPR 32. cikk |
| **Kockázatkezelés** | Kockázatnyilvántartás, kezelési tervek (az intézkedésnyilvántartásban vezetve), auditori szerepkör | ISO 27001 §6.1 |
| **Biztonsági célok** | KPI-követés haladási sávokkal, naptárintegráció | ISO 27001 §6.2 |
| **GDPR és adatvédelem** | Adatkezelési nyilvántartás, adatfeldolgozói megállapodások, DPIA, TOM-ok, érintetti kérelmek sora, 72 órás számláló, törlési napló e-mail-értesítésekkel | GDPR 13–35. cikk |
| **Eszközkezelés** | Eszköznyilvántartás, szerkeszthető eszköztípusok, védelmi célok (CIA + hitelesség) függőségi öröklődéssel, osztályozási szintek, EoL-követés | ISO 27001 A.5.9–5.12 |
| **BCM / BCP** | Üzleti hatáselemzés, folytonossági tervek, gyakorlatok | ISO 27001 A.5.29–5.30 / NIS2 |
| **Képzési nyilvántartás** | Képzési katalógus, teljesítés követése, tanúsítványok feltöltése | ISO 27001 A.6.3 |
| **Szállítókezelés** | Szállítói nyilvántartás, auditütemezés, kockázatértékelés | ISO 27001 A.5.19–5.22 |
| **Jog és szerződések** | Szerződések, titoktartási megállapodások, adatvédelmi tájékoztatók, lejárati naptár | |
| **Incidens-postaláda** | A CISO postaládája + nyilvános bejelentőűrlap (bejelentkezés nélkül) | NIS2 / BSI |
| **Irányítás** | Vezetőségi átvizsgálások, értekezleti jegyzőkönyvek, irányítási intézkedések (az intézkedésnyilvántartásban vezetve) | ISO 27001 §9.3 |
| **Jelentések** | Megfelelőségi mátrix (intézkedés × entitás), hiányjelentés, felülvizsgálati ciklusok, CSV-export | |
| **Auditmegállapítások** | Megállapításnyilvántartás (IST→SOLL→kockázat→ajánlás), intézkedési tervek, súlyosság és állapot követése, FIND-ÉÉÉÉ-NNNN hivatkozás | ISO 27001 §9.2 |
| **Auditkezelés** | Auditok ellenőrzőlistákkal, nemmegfelelőségekből eredő megállapítások, éves auditprogram (negyedéves terv, jóváhagyás), naptár és irányítópult, CSV/PDF-export | ISO 27001 §9.2, ISO 19011 |
| **Szabályzat-tudomásulvételek** | Szabályzatok ellenőrizhető kiosztása a munkatársaknak és a megértés visszaigazolása, központi auditbizonyíték | ISO 27001 7.3, A.6.3 |
| **NIS2** | A 21. cikk szerinti irányítási ellenőrzőlista (30 pont) és a 23. cikk szerinti bejelentési határidők automatikus riasztásokkal | NIS2 21. / 23. cikk |
| **Naptár** | Egyetlen naptár a modulok határidőihez: intézkedések, kockázatkezelések, auditok, felülvizsgálatok, szerződések, képzések | |
| **Útmutató (Guidance)** | Beépített kézikönyv és tudásbázis (modulútmutatók, szerepkör-útmutatók, saját dokumentumok) kereséssel, öt nyelven | |
| **Mobilalkalmazás (Android)** | Különálló Android-alkalmazás, offline működik, és Wi-Fin vagy fájlcsomagon keresztül szinkronizál a szerverrel: szinkronfiókok modulonkénti jogokkal, beállítás QR-kóddal; `STORAGE_BACKEND=json` szükséges. Még nincs nyilvánosan kiadva: ha előzetesen kipróbálná, vegye fel velünk a kapcsolatot a [projekt weboldalán](https://www.isms-builder.com/#contact) keresztül | |
| **Nyomon követhetőség** | Minden rekord kapcsolódik SoA-intézkedésekhez és szabályzati dokumentumokhoz — mindkét irányban | |
| **Szemantikus keresés** | Helyi MI-keresés Ollamán keresztül (nomic-embed-text), kulcsszavas tartalékkal | |
| **Több entitás** | A vállalatszerkezet fastruktúrája, entitásonkénti alkalmazhatóság az intézkedésekhez és szabályzatokhoz | |
| **Többnyelvű felület és demóadatok** | Teljes felület, demótartalom és modul-dokumentáció 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU / 🇪🇪 ET nyelven | |
| **Egyszeri bejelentkezés és LDAP** *(1.85, béta)* | OpenID Connect (Entra ID, Keycloak, Authentik, Okta …) és LDAP/AD; szerepkörök csoportokból; helyi fiókot soha nem vesz át | |
| **API-tokenek és webhookok** *(1.85, béta)* | Modulonkénti jogokkal rendelkező tokenek n8n, Make, Node-RED vagy szkriptek számára; aláírt, adattakarékos webhookok | |
| **Integrációk** *(1.85, béta)* | NetBox-eszközszinkron (csak olvasás), MI-felület Ollama vagy OpenAI-kompatibilis, Nextcloud/WebDAV; a fülek sorrendje beállítható | |
| **Bizonyítékvédelem** *(1.85, béta)* | Manipulációt felismerő auditnapló (HMAC-lánc, pecsétek, ellenőrzés bejelentkezés nélkül), törlésvédelem | |
| **Mellékelt katalógusok** *(1.85, béta)* | NIST CSF 2.0 (ISO 27001 kereszthivatkozásokkal), HIPAA Security Rule, AU ISM / Essential Eight, NIS2 végrehajtási rendelet, HU MK 7/2024 — alapértelmezés szerint kikapcsolva | NIST CSF / HIPAA / NIS2 |

A területenkénti részletes modul-dokumentáció (DE/EN/FR/NL/HU) a tárolóban található a
[`docs/module-*.md`](https://github.com/coolstartnow/isms-builder/tree/main/docs) fájlokban.

## ⚠ Fontos: az ISO-intézkedéseket kézzel kell telepíteni

Az **ISO 27001:2022, az ISO 9000:2015 és az ISO 9001:2015** szerzői jogvédelem alatt álló, az ISO
által kiadott szabványok. Az intézkedések meghatározásai (címek, leírások, követelményszöveg)
**nem részei** ennek a szoftvernek, és érvényes ISO-licenc nélkül nem terjeszthetők.

Az ISO 27001, ISO 9000 és ISO 9001 SoA-moduljai ezért intézkedéstartalom nélkül érkeznek — a
rendszergazdának kézzel kell importálnia azt (licencelt példányt kell beszerezni, JSON-fájlt kell
előkészíteni, majd futtatni: `bash scripts/import-iso-controls.sh path/to/iso-controls.json`).
**ISO-licenc nélkül** használható keretrendszerek: BSI IT-Grundschutz, EU NIS2, EUCS, EU MI-rendelet
és CRA — nyilvánosan elérhető uniós jogszabályokon és német szövetségi kiadványokon alapulnak, teljesen
előre telepítve. Az 1.85-tel (béta) további, nyilvános forrásokból származó katalógusok
érkeznek opcionális csomagként (NIST CSF 2.0, HIPAA Security Rule, AU ISM / Essential Eight,
NIS2 végrehajtási rendelet, HU MK 7/2024), mindegyik forrással és licenccel.

### Mellékelt katalógusok: források és licencek (1.85, béta)

Minden katalógus a SoA-ban feltünteti a forrást, a változatot, a licencet és a forrásmegjelölést. Röviden:

- **NIST CSF 2.0** — a National Institute of Standards and Technology engedélyével újraközölve (NIST CSWP 29); az ISO 27001-re mutató hivatkozások NIST-azonosítók, ISO-szöveg nélkül
- **HIPAA Security Rule** — 45 CFR §§ 164.308–164.316 a Code of Federal Regulationsben közzétett formában (amerikai szövetségi jog); nem hivatalos változat
- **AU ISM / Essential Eight** — © Commonwealth of Australia (Australian Signals Directorate), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); a címer kivételt képez
- **(EU) 2024/2690 NIS2 végrehajtási rendelet** — © Európai Unió, [EUR-Lex](https://eur-lex.europa.eu), továbbfelhasználás a 2011/833/EU határozat szerint; csak a Hivatalos Lap hiteles
- **HU MK 7/2024** — magyar jogszabály, nem áll szerzői jogi védelem alatt; csak a Magyar Közlönyben megjelent szöveg hiteles; az angol rövid címek saját fordítások
