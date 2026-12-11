# ISMS Builder — Wiki

*🇩🇪 Deutsch · 🇬🇧 [English](Home-en) · 🇫🇷 [Français](Home-fr) · 🇳🇱 [Nederlands](Home-nl) · 🇭🇺 [Magyar](Home-hu) · 🇪🇪 [Eesti](Home-et)*

**ISMS Builder** ist eine **selbst gehostete GRC-Plattform** (Governance, Risk & Compliance) mit
einem Informationssicherheits-Managementsystem (ISMS) als Kern. Sie deckt den kompletten
Compliance-Lebenszyklus ab — von Richtlinien, Risiken, Assets, Lieferanten, Audits und Vorfällen bis
zum Audit-Nachweis — für ISO 27001:2022, NIS2, DSGVO/GDPR, BSI IT-Grundschutz, ISO 22301 und weitere
Rahmenwerke wie NIST CSF 2.0 und die HIPAA Security Rule (mit 1.85, in der Beta), mit Querverweisen
zwischen ihnen.

**Keine Cloud. Keine SaaS-Gebühren. Deine Daten bleiben auf deinem Server.**

> Gedacht für KMU, IT-Teams und Berater, die ein echtes GRC-/ISMS-Tool brauchen — ohne
> fünfstelligen Vertrag mit einem Anbieter.

> **Sicherheits-Release 1.84.1 – bitte aktualisieren.** 1.84.1 ist **kein Funktions-Release**: Es behebt Sicherheitslücken
> ([Sicherheitshinweise](https://github.com/coolstartnow/isms-builder/security/advisories)), weitere Schwachstellen (Bremse für die öffentliche Vorfallmeldung, keine Demodaten im
> Produktivbetrieb, abgelaufene Lieferanten-Links) und bringt einen sicheren Update-Weg (`update.sh`). Neue Funktionen kommen mit dem nächsten
> Funktions-Release. **Aktualisieren Sie nur mit `update.sh` oder per Docker (`docker compose pull && docker compose up -d`)** –
> nie ein Quellcode-ZIP über die Anwendung entpacken und kein `git pull`, sonst werden Ihre Daten durch Demo-Dateien
> überschrieben. Anleitung: [Aktualisieren (ab 1.84.1)](https://github.com/coolstartnow/isms-builder/blob/main/docs/module-update.md) ·
> [Release 1.84.1](https://github.com/coolstartnow/isms-builder/releases/tag/v1.84.1)

> **Mit 1.85 (Beta):** Single Sign-On und LDAP, API-Tokens und Webhooks, NetBox-Abgleich, wählbare
> lokale KI-Schnittstelle, manipulationserkennendes Audit-Log und neue Control-Kataloge — siehe
> **[Vorschau 1.85](Vorschau-1.85-Beta)**.

## Einsatzbereich

Das Projekt ist als Werkzeug für einen einzelnen ISMS-Praktiker entstanden und daraus
gewachsen. Es ist Open Source, weil die Arbeit auch für andere nützlich sein kann — nicht
weil es ein getarntes kommerzielles Produkt ist.

- **Wofür es gebaut ist**: ein kleines ISMS-Team — oft eine Person, manchmal eine
  Handvoll — das die Dokumentation eines Managementsystems pflegt: Richtlinien, Risiken,
  Assets, Controls, Nachweise.
- **Was es von dir erwartet**: Selbst-Hosting bedeutet, Deployment, TLS, Härtung,
  Backups, Updates, Zugriffskontrolle und die Datenschutzpflichten für die gespeicherten
  Daten liegen bei dir. Das Projekt liefert eine sinnvolle Standardkonfiguration, keinen
  Managed Service.
- **Was es nicht ist**: kein gehostetes SaaS-Angebot, kein kommerzieller Support-Vertrag,
  kein SLA, keine Zertifizierung gegen einen Standard, keine Rechtsberatung.
- **Wer es pflegt**: eine Person, neben einer Vollzeitstelle. Issues und Diskussionen
  werden gelesen und beantwortet, meist innerhalb weniger Tage.

## Seiten in diesem Wiki

- **[Docker: Image nutzen & Umgebungsvariablen](Docker)** — wie man das fertige
  GHCR-Image einsetzt, JSON- vs. PostgreSQL/MariaDB-Betrieb, alle relevanten
  Umgebungsvariablen, und warum ein selbst gebautes Image meist unnötig ist
- **[Architektur & Module](Architektur-und-Module)** — Aufbau des Codes und Überblick
  über alle Module
- **[FAQ](FAQ)** — häufige Fragen
- **[Mitwirken](Mitwirken)** — wie man zum Projekt beiträgt
- **[Vorschau: Neues in Version 1.85 (Beta)](Vorschau-1.85-Beta)** — Funktionen in der
  Beta-Entwicklung, noch nicht veröffentlicht (auch auf [Englisch](Preview-1.85-Beta-en),
  [Französisch](Preview-1.85-Beta-fr), [Niederländisch](Preview-1.85-Beta-nl),
  [Ungarisch](Preview-1.85-Beta-hu) und [Estnisch](Preview-1.85-Beta-et))
- **[Neu in Version 1.84](Vorschau-1.84-Beta)** — veröffentlicht am 15. November 2026

## Verwandte Projekte

- **[NIS2 Quick-Check](https://github.com/coolstartnow/nis2-quickcheck)** — kostenloser NIS2-Selbstcheck (10 Bereiche × 5 Fragen,
  alle 27 Mitgliedstaaten, alle 24 EU-Amtssprachen), läuft vollständig im Browser.
- **[CRA-Check](https://coolstartnow.github.io/CRA-Check/?lang=de)** ([Quellcode](https://github.com/coolstartnow/CRA-Check)) —
  kostenlose Ersteinschätzung zum **Cyber Resilience Act** (Verordnung (EU) 2024/2847): bis zu 11 Fragen zu Anwendungsbereich,
  Ausnahmen, Rolle und Produktklasse, mit Konformitätsbewertungsverfahren, Pflichten je Rolle und Fristen. Eine einzelne
  HTML-Datei, offline nutzbar, kein Tracking, alle 24 EU-Amtssprachen. Keine Rechtsberatung.

Beide sind eigenständig, nicht Teil des ISMS Builders und für seine Nutzung nicht nötig.

## Wichtige externe Links

- [README](https://github.com/coolstartnow/isms-builder#readme) — Quick Start, vollständige
  Feature-Liste, Screenshots
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — ausführliche
  Modul-Dokumentation (DE/EN/FR/NL/HU/ET), Architektur-Referenz, OpenAPI-Spezifikation
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Roadmap](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
