# Architecture & Modules

*🇩🇪 [Deutsch](Architektur-und-Module) · 🇬🇧 English · 🇫🇷 [Français](Architecture-and-Modules-fr) · 🇳🇱 [Nederlands](Architecture-and-Modules-nl) · 🇭🇺 [Magyar](Architecture-and-Modules-hu) · 🇪🇪 [Eesti](Architecture-and-Modules-et)*

## Code structure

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

- **Auth:** JWT cookie (`sm_session`) with server-side sessions, bcrypt passwords, TOTP 2FA (enforceable org-wide); with 1.85 also single sign-on (OIDC) and LDAP/AD
- **RBAC:** `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Persistence:** JSON files (default/demo) or SQLite/MariaDB/PostgreSQL via Knex
- **AI:** Optional local AI — Ollama or (with 1.85) an OpenAI-compatible server; keyword search
  always available as fallback
- **Audit Log:** every create/update/delete/login action recorded, filterable, exportable; with 1.85
  optionally as a tamper-evident HMAC chain (evidence protection)

See [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture)
in the repo for C4 diagrams, the full data model, and the OpenAPI 3.0.3 spec (about 300
operations).

## Module overview

| Module | Description | Standards |
|---|---|---|
| **Policy Management** | Template CRUD, versioning, lifecycle (draft → review → approved → archived), space hierarchy, attachments | ISO 27001 §5 |
| **Statement of Applicability** | 147 built-in controls across 5 frameworks (BSI IT-Grundschutz, EU NIS2, EUCS, EU AI Act, CRA) plus ISO 27001 / 9000 / 9001 controls you import yourself (never shipped); with 1.85 (beta) six more catalogues with 1,988 controls — 15 frameworks and over 2,100 shipped controls in total; inline editing, gap analysis, cross-mapping | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
| **Measures Register** | One register for risk treatments, finding actions, governance measures and TOMs — responsible person, due date, status, evidence; assignable to SoA controls, findings and risks; earlier data is taken over on update | ISO 27001 §6.1.3 / GDPR Art. 32 |
| **Risk Management** | Risk register, treatment plans (kept in the measures register), auditor role | ISO 27001 §6.1 |
| **Security Goals** | KPI tracking with progress bars, calendar integration | ISO 27001 §6.2 |
| **GDPR & Privacy** | VVT, AV-contracts, DSFA, TOMs, DSAR queue, 72h-timer, deletion log with email alerts | DSGVO Art. 13–35 |
| **Asset Management** | Asset register, editable asset types, protection goals (CIA + authenticity) with dependency inheritance, classification levels, EoL tracking | ISO 27001 A.5.9–5.12 |
| **BCM / BCP** | Business Impact Analysis, continuity plans, exercises | ISO 27001 A.5.29–5.30 / NIS2 |
| **Training Records** | Training catalogue, completion tracking, certificate upload | ISO 27001 A.6.3 |
| **Supplier Management** | Vendor register, audit scheduling, risk assessment | ISO 27001 A.5.19–5.22 |
| **Legal & Contracts** | Contracts, NDAs, privacy policies, expiry calendar | |
| **Incident Inbox** | CISO inbox + public reporting form (no login required) | NIS2 / BSI |
| **Governance** | Management reviews, meeting minutes, governance measures (kept in the measures register) | ISO 27001 §9.3 |
| **Reports** | Compliance matrix (Control × Entity), gap report, review cycles, CSV export | |
| **Audit Findings** | Finding register (IST→SOLL→Risk→Recommendation), action plans, severity/status tracking, FIND-YYYY-NNNN ref | ISO 27001 §9.2 |
| **Audit Management** | Audits with checklists, findings from non-conformities, annual audit programme (quarterly plan, approval), calendar and dashboard, CSV/PDF export | ISO 27001 §9.2, ISO 19011 |
| **Policy Acknowledgements** | Verifiable distribution of policies to staff and confirmation of understanding, central audit evidence | ISO 27001 7.3, A.6.3 |
| **NIS2** | Art. 21 governance checklist (30 items) and Art. 23 reporting deadlines with automatic alerts | NIS2 Art. 21 / 23 |
| **Calendar** | One calendar for due dates across the modules: measures, risk treatments, audits, reviews, contracts, trainings | |
| **Guidance** | Built-in handbook and knowledge base (module guides, role guides, own documents) with search, in five languages | |
| **Mobile App (Android)** | Separate Android app, works offline and syncs with the server over Wi-Fi or a file bundle: sync accounts with per-module rights, set-up by QR code; requires `STORAGE_BACKEND=json`. Not publicly released yet: if you would like to try it beforehand, get in touch via the [project website](https://www.isms-builder.com/#contact) | |
| **Traceability** | Every record links to SoA controls + policy documents — bidirectional | |
| **Semantic Search** | Local AI search via Ollama (nomic-embed-text) with keyword fallback | |
| **Multi-Entity** | Corporate structure tree, per-entity applicability for controls and policies | |
| **Multilingual UI & Demo Data** | Full UI, demo content and module documentation in 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU / 🇪🇪 ET | |
| **Single Sign-On & LDAP** *(1.85, beta)* | OpenID Connect (Entra ID, Keycloak, Authentik, Okta …) and LDAP/AD; roles from groups; local accounts never taken over | |
| **API tokens & webhooks** *(1.85, beta)* | Tokens with per-module rights for n8n, Make, Node-RED or scripts; signed, data-minimal webhooks | |
| **Integrations** *(1.85, beta)* | NetBox asset sync (read-only), AI interface Ollama or OpenAI-compatible, Nextcloud/WebDAV; sub-tab order configurable | |
| **Evidence protection** *(1.85, beta)* | Tamper-evident audit log (HMAC chain, seals, verification without login), deletion lock | |
| **Built-in catalogues** *(1.85, beta)* | NIST CSF 2.0 (with ISO 27001 cross-references), HIPAA Security Rule, AU ISM / Essential Eight, NIS2 Implementing Regulation, HU MK 7/2024 — off by default | NIST CSF / HIPAA / NIS2 |

Detailed module documentation per area (DE/EN/FR/NL/HU/ET) lives in the repo under
[`docs/module-*.md`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

## ⚠ Important: ISO controls require manual installation

**ISO 27001:2022, ISO 9000:2015, and ISO 9001:2015** are copyright-protected standards
published by ISO. The control definitions (titles, descriptions, requirement text) are
**not included** in this software and must not be redistributed without a valid ISO
licence.

The SoA modules for ISO 27001, ISO 9000, and ISO 9001 therefore ship without control
content — the administrator must manually import it (obtain a licensed copy, prepare a
JSON file, run `bash scripts/import-iso-controls.sh path/to/iso-controls.json`).
Frameworks usable **without** an ISO licence: BSI IT-Grundschutz, EU NIS2, EUCS, EU AI
Act, and CRA — based on publicly available EU legislation and German federal
publications, fully pre-installed. With 1.85 (beta), further catalogues from public sources are shipped
as optional packs (NIST CSF 2.0, HIPAA Security Rule, AU ISM / Essential Eight, NIS2 Implementing
Regulation, HU MK 7/2024), each with its source and licence.

### Built-in catalogues: sources and licences (1.85, beta)

Each catalogue shows its source, version, licence and attribution in the SoA. In short:

- **NIST CSF 2.0** — republished courtesy of the National Institute of Standards and Technology (NIST CSWP 29); informative references to ISO 27001 are NIST identifiers, no ISO text
- **HIPAA Security Rule** — 45 CFR §§ 164.308–164.316 as published in the Code of Federal Regulations (U.S. federal regulation); not an official version
- **AU ISM / Essential Eight** — © Commonwealth of Australia (Australian Signals Directorate), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the Coat of Arms is excluded
- **NIS2 Implementing Regulation (EU) 2024/2690** — © European Union, [EUR-Lex](https://eur-lex.europa.eu), reuse under Commission Decision 2011/833/EU; only the Official Journal is authentic
- **HU MK 7/2024** — Hungarian legal norm, not protected by copyright; only the Magyar Közlöny version is authentic; English short titles are our own translation
