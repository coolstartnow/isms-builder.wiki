# Architektur & Module

*🇩🇪 Deutsch · 🇬🇧 [English](Architecture-and-Modules-en) · 🇫🇷 [Français](Architecture-and-Modules-fr) · 🇳🇱 [Nederlands](Architecture-and-Modules-nl) · 🇭🇺 [Magyar](Architecture-and-Modules-hu) · 🇪🇪 [Eesti](Architecture-and-Modules-et)*

## Code-Struktur

```
server/
  index.js          — Express-App-Setup, Router-Einbindung
  auth.js           — JWT-Auth, RBAC-Ränge, Session
  routes/           — 39 Express-Route-Module (eines pro Domäne)
  db/                — Datenspeicher (jsonStore / sqliteStore / orgSettingsStore / …)
  ai/                — KI-Anbindung (Ollama oder OpenAI-kompatibel), semantische Suche, Entwürfe
  sso/               — Anmeldung über OpenID Connect und LDAP (1.85, Beta)
  api/               — API-Tokens und Webhooks (1.85, Beta)
  audit/             — Nachweisschutz: Audit-Kette, Siegel, Prüfung (1.85, Beta)
  integrations/      — NetBox-Asset-Abgleich (1.85, Beta)
  catalogs/          — mitgelieferte Control-Kataloge als JSON-Pakete (1.85, Beta)
  reports.js         — Report-Generierung
ui/
  index.html         — SPA-Shell (Atlassian Dark Theme)
  app.js             — sämtliche Render-Funktionen, ~20.600 Zeilen Vanilla JS
  style.css          — CSS-Variablen, Dark Theme
data/                — JSON-Dateien / SQLite-DB (gitignored)
docs/
  ISMS-build-documentation.md  — vollständige Architektur-Referenz
  architecture/                — C4-Diagramme, Datenmodell, OpenAPI-3.0.3-Spezifikation
tests/                — Jest + Supertest + Headless-Chrome (rund 2.150 Tests in 180 Suiten)
```

- **Auth**: JWT-Cookie (`sm_session`), bcrypt-Passwörter, TOTP-2FA (org-weit erzwingbar)
- **RBAC**: `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Persistenz**: JSON-Dateien (Standard/Demo) oder SQLite/MariaDB/PostgreSQL via Knex
- **KI**: Optional lokales Ollama (nomic-embed-text); Keyword-Suche immer als Fallback
- **Audit-Log**: Jede Create/Update/Delete/Login-Aktion wird protokolliert, filterbar,
  exportierbar
- **Neu mit 1.85 (Beta)**: Single Sign-On (OIDC) und LDAP/AD, KI wahlweise über Ollama oder einen
  OpenAI-kompatiblen Server, Audit-Log optional als manipulationserkennende HMAC-Kette (Nachweisschutz)

Ausführlich: [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture)
im Repo (C4-Diagramme, vollständiges Datenmodell, OpenAPI 3.0.3 mit rund 300 Operationen).

## Module im Überblick

| Modul | Beschreibung | Standards |
|---|---|---|
| **Richtlinien-Management** | Template-CRUD, Versionierung, Lifecycle (Entwurf → Review → Genehmigt → Archiviert), Space-Hierarchie, Anhänge | ISO 27001 §5 |
| **Statement of Applicability** | 147 mitgelieferte Controls in 5 Frameworks (BSI IT-Grundschutz, EU NIS2, EUCS, EU AI Act, CRA) plus ISO 27001 / 9000 / 9001, die du selbst importierst (nicht mitgeliefert); mit 1.85 (Beta) sechs weitere Kataloge mit 1.988 Controls — insgesamt 15 Frameworks und über 2.100 mitgelieferte Controls; Inline-Bearbeitung, Gap-Analyse, Cross-Mapping | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
| **Maßnahmenregister** | Ein Register für Risiko-Behandlungen, Maßnahmen zu Feststellungen, Governance-Maßnahmen und TOMs — Verantwortlicher, Termin, Status, Nachweis; zuordenbar zu SoA-Controls, Feststellungen und Risiken; Übernahme früherer Daten beim Update | ISO 27001 §6.1.3 / DSGVO Art. 32 |
| **Risikomanagement** | Risikoregister, Behandlungspläne (liegen im Maßnahmenregister), Auditor-Rolle | ISO 27001 §6.1 |
| **Sicherheitsziele** | KPI-Tracking mit Fortschrittsbalken, Kalenderintegration | ISO 27001 §6.2 |
| **DSGVO & Datenschutz** | VVT, AV-Verträge, DSFA, TOMs, DSAR-Queue, 72h-Timer, Löschprotokoll mit E-Mail-Alarmen | DSGVO Art. 13–35 |
| **Asset-Management** | Asset-Register, editierbare Asset-Typen, Schutzziele (CIA + Authentizität) mit Abhängigkeits-Vererbung, Klassifizierungsstufen, EoL-Tracking | ISO 27001 A.5.9–5.12 |
| **BCM / BCP** | Business Impact Analysis, Kontinuitätspläne, Übungen | ISO 27001 A.5.29–5.30 / NIS2 |
| **Schulungsnachweise** | Schulungskatalog, Abschluss-Tracking, Zertifikats-Upload | ISO 27001 A.6.3 |
| **Lieferanten-Management** | Lieferantenregister, Audit-Planung, Risikobewertung | ISO 27001 A.5.19–5.22 |
| **Recht & Verträge** | Verträge, NDAs, Datenschutzerklärungen, Ablaufkalender | |
| **Incident-Postfach** | CISO-Postfach + öffentliches Meldeformular (ohne Login) | NIS2 / BSI |
| **Governance** | Management-Reviews, Sitzungsprotokolle, Governance-Maßnahmen (im Maßnahmenregister geführt) | ISO 27001 §9.3 |
| **Reports** | Compliance-Matrix (Control × Entität), Gap-Report, Review-Zyklen, CSV-Export | |
| **Audit-Findings** | Finding-Register (IST→SOLL→Risiko→Empfehlung), Maßnahmenpläne, Schweregrad/Status, FIND-YYYY-NNNN-Referenz | ISO 27001 §9.2 |
| **Audit-Verwaltung** | Audits mit Prüfpunkten, Feststellungen aus Abweichungen, Jahres-Auditprogramm (Quartalsplan, Genehmigung), Kalender und Dashboard, CSV/PDF-Export | ISO 27001 §9.2, ISO 19011 |
| **Richtlinien-Bestätigungen** | Nachweisbare Verteilung von Richtlinien an Mitarbeitende und Bestätigung der Kenntnisnahme, zentraler Audit-Nachweis | ISO 27001 7.3, A.6.3 |
| **NIS2** | Art.-21-Governance-Checkliste (30 Punkte) und Art.-23-Meldefristen mit automatischen Warnungen | NIS2 Art. 21 / 23 |
| **Kalender** | Ein Kalender für Fristen aus allen Modulen: Maßnahmen, Risiko-Behandlungen, Audits, Reviews, Verträge, Schulungen | |
| **Guidance** | Eingebautes Handbuch und Wissensbasis (Modul- und Rollenanleitungen, eigene Dokumente) mit Suche, in fünf Sprachen | |
| **Mobile App (Android)** | Eigenständige Android-App, offline nutzbar, Abgleich mit dem Server über WLAN oder Datei: Sync-Konten mit Rechten je Modul, Einrichtung per QR-Code; nur mit `STORAGE_BACKEND=json`. Noch nicht öffentlich veröffentlicht: Wer sie vorab ausprobieren möchte, nimmt Kontakt über die [Projektseite](https://www.isms-builder.com/#contact) auf | |
| **Traceability** | Jeder Datensatz verlinkt bidirektional zu SoA-Controls + Richtliniendokumenten | |
| **Semantische Suche** | Lokale KI-Suche via Ollama (nomic-embed-text) mit Keyword-Fallback | |
| **Multi-Entity** | Konzernstruktur-Baum, entitätsspezifische Anwendbarkeit für Controls und Richtlinien | |
| **Mehrsprachige UI & Demodaten** | Vollständige UI, Demo-Inhalte und Modul-Dokumentation in 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU / 🇪🇪 ET | |
| **Single Sign-On & LDAP** *(1.85, Beta)* | OpenID Connect (Entra ID, Keycloak, Authentik, Okta …) und LDAP/AD; Rollen aus Gruppen; lokale Konten werden nie übernommen | |
| **API-Tokens & Webhooks** *(1.85, Beta)* | Tokens mit Rechten je Modul für n8n, Make, Node-RED oder Skripte; signierte, datensparsame Webhooks | |
| **Integrationen** *(1.85, Beta)* | NetBox-Asset-Abgleich (nur lesend), KI-Schnittstelle Ollama oder OpenAI-kompatibel, Nextcloud/WebDAV; Reihenfolge der Reiter einstellbar | |
| **Nachweisschutz** *(1.85, Beta)* | Manipulationserkennendes Audit-Log (HMAC-Kette, Siegel, Prüfung ohne Anmeldung), Löschschutz | |
| **Mitgelieferte Kataloge** *(1.85, Beta)* | NIST CSF 2.0 (mit Querverweisen zu ISO 27001), HIPAA Security Rule, AU ISM / Essential Eight, NIS2-Durchführungsverordnung, HU MK 7/2024 — standardmäßig aus | NIST CSF / HIPAA / NIS2 |

Ausführliche Modul-Dokumentation je Bereich (DE/EN/FR/NL/HU) liegt im Repo unter
[`docs/module-*.md`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

## ⚠ Wichtig: ISO-Controls erfordern manuelle Installation

**ISO 27001:2022, ISO 9000:2015 und ISO 9001:2015** sind urheberrechtlich geschützte,
von der ISO veröffentlichte Standards. Die Control-Definitionen (Titel, Beschreibungen,
Anforderungstexte) sind **nicht im Projekt enthalten** und dürfen ohne gültige
ISO-Lizenz nicht weiterverbreitet werden.

Die SoA-Module für ISO 27001, ISO 9000 und ISO 9001 liefern daher ohne Control-Inhalte
aus — der Administrator muss diese manuell importieren (lizenzierte Kopie besorgen,
JSON-Datei vorbereiten, `bash scripts/import-iso-controls.sh path/to/iso-controls.json`
ausführen). Rahmenwerke, die **ohne** ISO-Lizenz sofort nutzbar sind: BSI IT-Grundschutz,
EU NIS2, EUCS, EU AI Act und CRA — basierend auf öffentlich verfügbarer EU-Gesetzgebung
und deutschen Bundespublikationen, vollständig vorinstalliert. Mit 1.85 (Beta) kommen weitere Kataloge aus öffentlichen Quellen als
abschaltbare Pakete dazu (NIST CSF 2.0, HIPAA Security Rule, AU ISM / Essential Eight,
NIS2-Durchführungsverordnung, HU MK 7/2024), jeweils mit Quelle und Lizenz.

### Mitgelieferte Kataloge: Quellen und Lizenzen (1.85, Beta)

Jeder Katalog nennt in der SoA Quelle, Fassung, Lizenz und Namensnennung. Kurz:

- **NIST CSF 2.0** — Republished courtesy of the National Institute of Standards and Technology (NIST CSWP 29); Querverweise zu ISO 27001 sind Kennungen von NIST, kein ISO-Text
- **HIPAA Security Rule** — 45 CFR §§ 164.308–164.316 wie im Code of Federal Regulations veröffentlicht (US-Bundesrecht); keine amtliche Fassung
- **AU ISM / Essential Eight** — © Commonwealth of Australia (Australian Signals Directorate), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); das Staatswappen ist ausgenommen
- **NIS2-Durchführungsverordnung (EU) 2024/2690** — © Europäische Union, [EUR-Lex](https://eur-lex.europa.eu), Weiterverwendung nach Beschluss 2011/833/EU; verbindlich ist nur das Amtsblatt
- **HU MK 7/2024** — ungarische Rechtsnorm, nicht urheberrechtlich geschützt; verbindlich ist nur die Fassung im Magyar Közlöny; englische Kurztitel sind unsere eigene Übersetzung
