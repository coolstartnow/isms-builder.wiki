# Architectuur en modules

*🇩🇪 [Deutsch](Architektur-und-Module) · 🇬🇧 [English](Architecture-and-Modules-en) · 🇫🇷 [Français](Architecture-and-Modules-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](Architecture-and-Modules-hu) · 🇪🇪 [Eesti](Architecture-and-Modules-et)*

## Codestructuur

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

- **Authenticatie:** JWT-cookie (`sm_session`), bcrypt-wachtwoorden, TOTP-2FA (organisatiebreed af
  te dwingen)
- **RBAC:** `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Opslag:** JSON-bestanden (standaard/demo) of SQLite/MariaDB/PostgreSQL via Knex
- **AI:** optionele lokale Ollama (nomic-embed-text); zoeken op trefwoorden is altijd beschikbaar
  als terugvaloptie
- **Auditlog:** elke aanmaak-, wijzigings-, verwijder- en inlogactie wordt vastgelegd, is te
  filteren en te exporteren
- **Nieuw met 1.85 (bèta):** single sign-on (OIDC) en LDAP/AD, AI via Ollama of een OpenAI-compatibele
  server, auditlog optioneel als HMAC-keten die manipulatie detecteert (bewijsbescherming)

Zie [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture)
in de repository voor C4-diagrammen, het volledige gegevensmodel en de OpenAPI 3.0.3-specificatie
(circa 300 operaties).

## Overzicht van de modules

| Module | Beschrijving | Normen |
|---|---|---|
| **Beleidsbeheer** | CRUD van sjablonen, versiebeheer, levenscyclus (concept → beoordeling → goedgekeurd → gearchiveerd), ruimtehiërarchie, bijlagen | ISO 27001 §5 |
| **Verklaring van toepasselijkheid (SoA)** | 147 ingebouwde maatregelen in 5 kaders (BSI IT-Grundschutz, EU NIS2, EUCS, EU-AI-verordening, CRA) plus ISO 27001 / 9000 / 9001-maatregelen die u zelf importeert (nooit meegeleverd); met 1.85 (bèta) zes extra catalogi met 1.988 maatregelen — in totaal 15 kaders en meer dan 2.100 meegeleverde maatregelen; direct bewerken, gap-analyse, kruisverwijzingen | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
| **Maatregelenregister** | Eén register voor risicobehandelingen, acties naar aanleiding van bevindingen, governancemaatregelen en TOMs — verantwoordelijke, einddatum, status, bewijs; toewijsbaar aan SoA-maatregelen, bevindingen en risico's; eerdere gegevens worden bij een update overgenomen | ISO 27001 §6.1.3 / AVG art. 32 |
| **Risicomanagement** | Risicoregister, behandelplannen (bewaard in het maatregelenregister), auditorrol | ISO 27001 §6.1 |
| **Beveiligingsdoelen** | KPI-bewaking met voortgangsbalken, kalenderintegratie | ISO 27001 §6.2 |
| **AVG en privacy** | Register van verwerkingsactiviteiten, verwerkersovereenkomsten, DPIA, TOMs, wachtrij voor verzoeken van betrokkenen, 72-uurstimer, verwijderlog met e-mailmeldingen | AVG art. 13–35 |
| **Assetbeheer** | Assetregister, bewerkbare assettypen, beschermingsdoelen (CIA + authenticiteit) met overerving van afhankelijkheden, classificatieniveaus, EoL-bewaking | ISO 27001 A.5.9–5.12 |
| **BCM / BCP** | Business-impactanalyse, continuïteitsplannen, oefeningen | ISO 27001 A.5.29–5.30 / NIS2 |
| **Trainingsregistraties** | Trainingscatalogus, bewaking van voltooiing, uploaden van certificaten | ISO 27001 A.6.3 |
| **Leveranciersbeheer** | Leveranciersregister, auditplanning, risicobeoordeling | ISO 27001 A.5.19–5.22 |
| **Juridisch en contracten** | Contracten, geheimhoudingsovereenkomsten, privacyverklaringen, kalender voor einddata | |
| **Incidentenpostbus** | Postbus van de CISO + openbaar meldformulier (zonder inloggen) | NIS2 / BSI |
| **Governance** | Managementbeoordelingen, vergaderverslagen, governancemaatregelen (bewaard in het maatregelenregister) | ISO 27001 §9.3 |
| **Rapporten** | Nalevingsmatrix (maatregel × entiteit), gaprapport, beoordelingscycli, CSV-export | |
| **Auditbevindingen** | Bevindingenregister (IST→SOLL→risico→aanbeveling), actieplannen, bewaking van ernst en status, referentie FIND-JJJJ-NNNN | ISO 27001 §9.2 |
| **Auditbeheer** | Audits met controlelijsten, bevindingen uit afwijkingen, jaarlijks auditprogramma (kwartaalplanning, goedkeuring), kalender en dashboard, CSV/PDF-export | ISO 27001 §9.2, ISO 19011 |
| **Beleidsbevestigingen** | Controleerbare verspreiding van beleid onder medewerkers en bevestiging van kennisname, centraal auditbewijs | ISO 27001 7.3, A.6.3 |
| **NIS2** | Governancechecklist art. 21 (30 punten) en meldtermijnen art. 23 met automatische meldingen | NIS2 art. 21 / 23 |
| **Kalender** | Eén kalender voor einddata over de modules heen: maatregelen, risicobehandelingen, audits, beoordelingen, contracten, trainingen | |
| **Handleiding (Guidance)** | Ingebouwd handboek en kennisbank (modulehandleidingen, rolhandleidingen, eigen documenten) met zoekfunctie, in vijf talen | |
| **Mobiele app (Android)** | Aparte Android-app die offline werkt en via wifi of een bestandsbundel met de server synchroniseert: synchronisatieaccounts met rechten per module, instellen met QR-code; vereist `STORAGE_BACKEND=json`. Nog niet openbaar uitgebracht: wilt u de app vooraf proberen, neem dan contact op via de [projectwebsite](https://www.isms-builder.com/#contact) | |
| **Traceerbaarheid** | Elk record is gekoppeld aan SoA-maatregelen en beleidsdocumenten — in beide richtingen | |
| **Semantisch zoeken** | Lokaal zoeken met AI via Ollama (nomic-embed-text) met terugval op trefwoorden | |
| **Meerdere entiteiten** | Boomstructuur van de concernstructuur, toepasselijkheid per entiteit voor maatregelen en beleid | |
| **Meertalige interface en demogegevens** | Volledige interface, democontent en moduledocumentatie in 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU / 🇪🇪 ET | |
| **Single sign-on en LDAP** *(1.85, bèta)* | OpenID Connect (Entra ID, Keycloak, Authentik, Okta …) en LDAP/AD; rollen uit groepen; lokale accounts worden nooit overgenomen | |
| **API-tokens en webhooks** *(1.85, bèta)* | Tokens met rechten per module voor n8n, Make, Node-RED of scripts; ondertekende, dataminimale webhooks | |
| **Integraties** *(1.85, bèta)* | NetBox-assetsynchronisatie (alleen lezen), AI-interface Ollama of OpenAI-compatibel, Nextcloud/WebDAV; volgorde van de tabbladen instelbaar | |
| **Bewijsbescherming** *(1.85, bèta)* | Auditlog dat manipulatie detecteert (HMAC-keten, zegels, controle zonder aanmelding), verwijderbeveiliging | |
| **Meegeleverde catalogi** *(1.85, bèta)* | NIST CSF 2.0 (met kruisverwijzingen naar ISO 27001), HIPAA Security Rule, AU ISM / Essential Eight, NIS2-uitvoeringsverordening, HU MK 7/2024 — standaard uit | NIST CSF / HIPAA / NIS2 |

Gedetailleerde moduledocumentatie per gebied (DE/EN/FR/NL/HU) staat in de repository onder
[`docs/module-*.md`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

## ⚠ Belangrijk: ISO-maatregelen moeten handmatig worden geïnstalleerd

**ISO 27001:2022, ISO 9000:2015 en ISO 9001:2015** zijn auteursrechtelijk beschermde normen die
door ISO worden uitgegeven. De maatregeldefinities (titels, beschrijvingen, eistekst) zijn **niet
opgenomen** in deze software en mogen niet zonder geldige ISO-licentie worden herdistribueerd.

De SoA-modules voor ISO 27001, ISO 9000 en ISO 9001 worden daarom zonder maatregelinhoud
geleverd — de beheerder moet die handmatig importeren (een gelicentieerd exemplaar verkrijgen, een
JSON-bestand voorbereiden, `bash scripts/import-iso-controls.sh path/to/iso-controls.json`
uitvoeren). Kaders die **zonder** ISO-licentie bruikbaar zijn: BSI IT-Grundschutz, EU NIS2, EUCS,
EU-AI-verordening en CRA — gebaseerd op openbaar beschikbare EU-wetgeving en Duitse federale
publicaties, volledig voorgeïnstalleerd.

Met 1.85 (bèta) komen extra catalogi uit openbare bronnen als optionele pakketten (NIST CSF 2.0,
HIPAA Security Rule, AU ISM / Essential Eight, NIS2-uitvoeringsverordening, HU MK 7/2024), elk met
bron en licentie.

### Meegeleverde catalogi: bronnen en licenties (1.85, bèta)

Elke catalogus toont in de SoA bron, versie, licentie en naamsvermelding. Kort:

- **NIST CSF 2.0** — republished courtesy of the National Institute of Standards and Technology (NIST CSWP 29); kruisverwijzingen naar ISO 27001 zijn NIST-nummers, geen ISO-tekst
- **HIPAA Security Rule** — 45 CFR §§ 164.308–164.316 zoals gepubliceerd in de Code of Federal Regulations (Amerikaanse federale regelgeving); geen officiële versie
- **AU ISM / Essential Eight** — © Commonwealth of Australia (Australian Signals Directorate), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); het staatswapen is uitgezonderd
- **NIS2-uitvoeringsverordening (EU) 2024/2690** — © Europese Unie, [EUR-Lex](https://eur-lex.europa.eu), hergebruik volgens Besluit 2011/833/EU; alleen het Publicatieblad is authentiek
- **HU MK 7/2024** — Hongaarse rechtsnorm, niet auteursrechtelijk beschermd; alleen de versie in de Magyar Közlöny is authentiek; Engelse korte titels zijn onze eigen vertaling
