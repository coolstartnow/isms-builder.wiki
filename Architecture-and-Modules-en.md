# Architecture & Modules

*🇩🇪 [Deutsch](Architektur-und-Module) · 🇬🇧 English · 🇫🇷 [Français](Architecture-and-Modules-fr) · 🇳🇱 [Nederlands](Architecture-and-Modules-nl) · 🇭🇺 [Magyar](Architecture-and-Modules-hu) · 🇪🇪 [Eesti](Architecture-and-Modules-et)*

## Code structure

```
server/
  index.js          — Express app setup, router mounts
  auth.js           — JWT auth, RBAC ranks, session
  routes/            — 31 Express route modules (one per domain)
  db/                 — Data stores (jsonStore / sqliteStore / orgSettingsStore / …)
  ai/                 — Semantic search (embedder, embeddingStore, lexicalSearch)
  reports.js          — Report generation logic
ui/
  index.html          — SPA shell (Atlassian Dark Theme)
  app.js              — all render functions, ~17,600 lines vanilla JS
  style.css           — CSS variables, dark theme
data/                 — JSON files / SQLite DB (gitignored)
docs/
  ISMS-build-documentation.md  — full architecture reference
  architecture/                — C4 diagrams, data model, OpenAPI 3.0.3 spec
tests/                 — Jest + Supertest (900+ tests, --runInBand)
```

- **Auth:** JWT cookie (`sm_session`), bcrypt passwords, TOTP 2FA (enforceable org-wide)
- **RBAC:** `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Persistence:** JSON files (default/demo) or SQLite/MariaDB/PostgreSQL via Knex
- **AI:** Optional local Ollama (nomic-embed-text); keyword search always available as
  fallback
- **Audit Log:** every create/update/delete/login action recorded, filterable, exportable

See [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture)
in the repo for C4 diagrams, the full data model, and the OpenAPI 3.0.3 spec (250
operations).

## Module overview

| Module | Description | Standards |
|---|---|---|
| **Policy Management** | Template CRUD, versioning, lifecycle (draft → review → approved → archived), space hierarchy, attachments | ISO 27001 §5 |
| **Statement of Applicability** | 147 built-in controls across 5 frameworks (BSI IT-Grundschutz, EU NIS2, EUCS, EU AI Act, CRA) plus ISO 27001 / 9000 / 9001 controls you import yourself (never shipped), inline editing, gap analysis, cross-mapping | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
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
| **Multilingual UI & Demo Data** | Full UI, demo content and module documentation in 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU · 🇪🇪 ET (in beta) | |

Detailed module documentation per area (DE/EN/FR/NL/HU) lives in the repo under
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
publications, fully pre-installed.
