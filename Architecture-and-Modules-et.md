# Arhitektuur ja moodulid

*🇩🇪 [Deutsch](Architektur-und-Module) · 🇬🇧 [English](Architecture-and-Modules-en) · 🇫🇷 [Français](Architecture-and-Modules-fr) · 🇳🇱 [Nederlands](Architecture-and-Modules-nl) · 🇭🇺 [Magyar](Architecture-and-Modules-hu) · 🇪🇪 Eesti*

## Koodi ülesehitus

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

- **Autentimine:** JWT-küpsis (`sm_session`), bcrypt-paroolid, TOTP 2FA (kogu organisatsioonile
  kohustuslikuks tehtav)
- **RBAC:** `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Püsisalvestus:** JSON-failid (vaikimisi/demo) või SQLite/MariaDB/PostgreSQL Knexi kaudu
- **TI:** valikuline kohalik Ollama (nomic-embed-text); märksõnaotsing on alati varuvariandina
  olemas
- **Auditilogi:** iga loomise, muutmise, kustutamise ja sisselogimise toiming salvestatakse,
  on filtreeritav ja eksporditav
- **Uus versioonis 1.85 (beeta):** ühekordne sisselogimine (OIDC) ja LDAP/AD, TI Ollama või
  OpenAI-ühilduva serveri kaudu, auditilogi valikuliselt manipuleerimist tuvastava HMAC-ahelana

C4 diagrammide, täieliku andmemudeli ja OpenAPI 3.0.3 spetsifikatsiooni (umbes 300 operatsiooni) kohta vt
hoidlas kausta [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture).

## Moodulite ülevaade

| Moodul | Kirjeldus | Standardid |
|---|---|---|
| **Poliitikate haldus** | Mallide CRUD, versioonihaldus, elutsükkel (mustand → ülevaatus → kinnitatud → arhiveeritud), ruumihierarhia, manused | ISO 27001 §5 |
| **Kohaldatavuse deklaratsioon (SoA)** | 147 sisseehitatud meedet 5 raamistikus (BSI IT-Grundschutz, ELi NIS2, EUCS, ELi tehisintellekti määrus, CRA) ning ISO 27001 / 9000 / 9001 meetmed, mille impordite ise (neid ei levitata kunagi); versiooniga 1.85 (beeta) kuus lisakataloogi 1988 meetmega — kokku 15 raamistikku ja üle 2100 kaasas oleva meetme; muutmine otse tabelis, lünkade analüüs, ristkaardistus | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
| **Abinõude register** | Üks register riskikäsitluste, leidudest tulenevate tegevuste, juhtimisabinõude ja TOM-ide jaoks — vastutaja, tähtaeg, olek, tõend; seotav SoA meetmete, leidude ja riskidega; varasemad andmed võetakse uuendamisel üle | ISO 27001 §6.1.3 / GDPR art 32 |
| **Riskijuhtimine** | Riskiregister, käsitluskavad (peetakse abinõude registris), audiitori roll | ISO 27001 §6.1 |
| **Turvaeesmärgid** | KPI-de jälgimine edenemisribadega, kalendriintegratsioon | ISO 27001 §6.2 |
| **GDPR ja privaatsus** | Töötlemistoimingute register, volitatud töötleja lepingud, mõjuhinnang (DPIA), TOM-id, andmesubjekti taotluste järjekord, 72 tunni taimer, kustutuslogi e-posti teavitustega | GDPR art 13–35 |
| **Varade haldus** | Vararegister, muudetavad varatüübid, kaitseeesmärgid (CIA + autentsus) sõltuvuste pärimisega, klassifitseerimistasemed, kasutusea lõpu jälgimine | ISO 27001 A.5.9–5.12 |
| **BCM / BCP** | Äritegevuse mõjuanalüüs, talitluspidevuse kavad, harjutused | ISO 27001 A.5.29–5.30 / NIS2 |
| **Koolituskirjed** | Koolituskataloog, läbimise jälgimine, sertifikaatide üleslaadimine | ISO 27001 A.6.3 |
| **Tarnijate haldus** | Tarnijaregister, auditite planeerimine, riskihindamine | ISO 27001 A.5.19–5.22 |
| **Õigus ja lepingud** | Lepingud, konfidentsiaalsuslepingud, privaatsuspoliitikad, aegumiskalender | |
| **Intsidentide postkast** | CISO postkast + avalik teatamisvorm (ilma sisselogimiseta) | NIS2 / BSI |
| **Juhtimine** | Juhtkonna ülevaatused, koosolekute protokollid, juhtimisabinõud (peetakse abinõude registris) | ISO 27001 §9.3 |
| **Aruanded** | Vastavusmaatriks (meede × üksus), lünkade aruanne, ülevaatustsüklid, CSV-eksport | |
| **Auditi leiud** | Leidude register (IST→SOLL→risk→soovitus), tegevuskavad, tõsiduse ja oleku jälgimine, viide FIND-AAAA-NNNN | ISO 27001 §9.2 |
| **Auditite haldus** | Auditid kontrollnimekirjadega, mittevastavustest tulenevad leiud, aastane auditiprogramm (kvartaalne plaan, kinnitamine), kalender ja töölaud, CSV/PDF-eksport | ISO 27001 §9.2, ISO 19011 |
| **Poliitikatega tutvumise kinnitused** | Poliitikate kontrollitav jagamine töötajatele ja arusaamise kinnitamine, keskne auditi tõend | ISO 27001 7.3, A.6.3 |
| **NIS2** | Artikli 21 juhtimise kontrollnimekiri (30 punkti) ja artikli 23 teavitustähtajad automaatsete hoiatustega | NIS2 art 21 / 23 |
| **Kalender** | Üks kalender moodulite tähtaegadele: abinõud, riskikäsitlused, auditid, ülevaatused, lepingud, koolitused | |
| **Juhend (Guidance)** | Sisseehitatud käsiraamat ja teadmistebaas (moodulijuhendid, rollijuhendid, oma dokumendid) otsinguga, viies keeles | |
| **Mobiilirakendus (Android)** | Eraldi Androidi rakendus, töötab võrguühenduseta ja sünkroonib serveriga Wi-Fi või failipaketi kaudu: sünkroonikontod moodulipõhiste õigustega, seadistamine QR-koodiga; vajab `STORAGE_BACKEND=json`. Pole veel avalikult välja antud: kui soovite seda eelnevalt proovida, võtke meiega ühendust [projekti veebilehe](https://www.isms-builder.com/#contact) kaudu | |
| **Jälgitavus** | Iga kirje on seotud SoA meetmete ja poliitikadokumentidega — mõlemas suunas | |
| **Semantiline otsing** | Kohalik TI-otsing Ollama kaudu (nomic-embed-text) märksõnade varuvariandiga | |
| **Mitu üksust** | Kontserni struktuuri puu, üksusepõhine kohaldatavus meetmetele ja poliitikatele | |
| **Mitmekeelne liides ja demoandmed** | Täielik liides, demosisu ja moodulite dokumentatsioon keeltes 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU / 🇪🇪 ET | |
| **Ühekordne sisselogimine ja LDAP** *(1.85, beeta)* | OpenID Connect (Entra ID, Keycloak, Authentik, Okta …) ja LDAP/AD; rollid gruppidest; kohalikke kontosid ei võeta kunagi üle | |
| **API-tõendid ja veebikonksud** *(1.85, beeta)* | Mooduli kaupa õigustega tõendid n8n-i, Make'i, Node-REDi või skriptide jaoks; allkirjastatud, andmesäästlikud veebikonksud | |
| **Integratsioonid** *(1.85, beeta)* | NetBoxi varade sünkroonimine (ainult lugemine), TI-liides Ollama või OpenAI-ühilduv, Nextcloud/WebDAV; vahekaartide järjekord määratav | |
| **Tõendikaitse** *(1.85, beeta)* | Manipuleerimist tuvastav auditilogi (HMAC-ahel, pitserid, kontroll ilma sisselogimiseta), kustutuskaitse | |
| **Kaasas olevad kataloogid** *(1.85, beeta)* | NIST CSF 2.0 (ristviidetega ISO 27001-le), HIPAA Security Rule, AU ISM / Essential Eight, NIS2 rakendusmäärus, HU MK 7/2024 — vaikimisi välja lülitatud | NIST CSF / HIPAA / NIS2 |

Üksikasjalik moodulite dokumentatsioon valdkondade kaupa (DE/EN/FR/NL/HU) asub hoidlas failides
[`docs/module-*.md`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

## ⚠ Oluline: ISO meetmed tuleb käsitsi paigaldada

**ISO 27001:2022, ISO 9000:2015 ja ISO 9001:2015** on autoriõigusega kaitstud standardid, mida annab
välja ISO. Meetmete määratlused (pealkirjad, kirjeldused, nõuete tekst) **ei kuulu** selle tarkvara
koosseisu ja neid ei tohi ilma kehtiva ISO litsentsita levitada.

ISO 27001, ISO 9000 ja ISO 9001 SoA moodulid tarnitakse seetõttu ilma meetmete sisuta —
administraator peab selle käsitsi importima (hankida litsentseeritud eksemplar, valmistada ette
JSON-fail, käivitada `bash scripts/import-iso-controls.sh path/to/iso-controls.json`).
Raamistikud, mida saab kasutada **ilma** ISO litsentsita: BSI IT-Grundschutz, ELi NIS2, EUCS, ELi
tehisintellekti määrus ja CRA — need põhinevad avalikult kättesaadaval ELi õigusel ja Saksa
liidu avaldistel ning on täielikult eelinstallitud. Versiooniga 1.85 (beeta) lisanduvad avalikest allikatest pärit kataloogid
valikuliste pakettidena (NIST CSF 2.0, HIPAA Security Rule, AU ISM / Essential Eight,
NIS2 rakendusmäärus, HU MK 7/2024), igaüks koos allika ja litsentsiga.

### Kaasas olevad kataloogid: allikad ja litsentsid (1.85, beeta)

Iga kataloog näitab SoA-s allikat, versiooni, litsentsi ja viidet autorile. Lühidalt:

- **NIST CSF 2.0** — avaldatud National Institute of Standards and Technology loal (NIST CSWP 29); ristviited ISO 27001-le on NISTi tunnused, ISO teksti pole
- **HIPAA Security Rule** — 45 CFR §§ 164.308–164.316 Code of Federal Regulationsis avaldatud kujul (USA föderaalõigus); ei ole ametlik versioon
- **AU ISM / Essential Eight** — © Commonwealth of Australia (Australian Signals Directorate), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); vapp on välja arvatud
- **NIS2 rakendusmäärus (EL) 2024/2690** — © Euroopa Liit, [EUR-Lex](https://eur-lex.europa.eu), taaskasutus komisjoni otsuse 2011/833/EL alusel; autentne on ainult Euroopa Liidu Teataja
- **HU MK 7/2024** — Ungari õigusakt, autoriõigusega kaitsmata; autentne on ainult Magyar Közlönys avaldatud versioon; ingliskeelsed lühipealkirjad on meie tõlge
