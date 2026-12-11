# ISMS Builder — Wiki

*🇩🇪 [Deutsch](Home) · 🇬🇧 English · 🇫🇷 [Français](Home-fr) · 🇳🇱 [Nederlands](Home-nl) · 🇭🇺 [Magyar](Home-hu) · 🇪🇪 [Eesti](Home-et)*

**ISMS Builder** is a **self-hosted GRC platform** (governance, risk and compliance) with an
Information Security Management System at its core. It covers the full compliance lifecycle —
from policy authoring, risks, assets, suppliers, audits and incidents to audit evidence — for
ISO 27001:2022, NIS2, GDPR/DSGVO, BSI IT-Grundschutz, ISO 22301 and further frameworks such as
NIST CSF 2.0 and the HIPAA Security Rule (with 1.85, in beta), with cross-references between them.

**No cloud. No SaaS fees. Your data stays on your server.**

> Designed for SMEs, IT teams, and consultants who need a real GRC/ISMS tool without a
> five-figure vendor contract.

> **Security release 1.84.1 – please update.** 1.84.1 is **not a feature release**: it fixes security issues
> ([advisories](https://github.com/coolstartnow/isms-builder/security/advisories)) and further weaknesses (rate limit for the public incident report, no demo data in production,
> expired supplier links) and adds a safe update path (`update.sh`). New features come with the next feature release. **Update only with `update.sh`
> or via Docker (`docker compose pull && docker compose up -d`)** – never extract a source ZIP over the application and
> do not use `git pull`, otherwise demo files overwrite your data. Guide:
> [Updating (from 1.84.1)](https://github.com/coolstartnow/isms-builder/blob/main/docs/module-update.en.md) ·
> [Release 1.84.1](https://github.com/coolstartnow/isms-builder/releases/tag/v1.84.1)

> **Coming with 1.85 (beta):** single sign-on and LDAP, API tokens and webhooks, NetBox
> asset sync, a selectable local AI interface, a tamper-evident audit log and new control
> catalogues — see **[Preview 1.85](Preview-1.85-Beta-en)**.

## Intended Use and Scope

This project began as a working tool for a single ISMS practitioner and grew from there.
It is open source because the work may be useful to others — not because it is a
commercial product in disguise.

- **What it is built for**: a small ISMS team — often one person, sometimes a handful —
  that authors and maintains the documentation of a management system: policies, risks,
  assets, controls, evidence.
- **What it expects of you**: self-hosting means deployment, TLS, hardening, backups,
  updates, access control, and the data protection obligations for whatever you store are
  yours. The project ships a reasonable default configuration, not a managed service.
- **What it is not**: no hosted SaaS offering, no commercial support contract, no SLA, no
  certification against any standard, and no legal advice.
- **Who maintains it**: one person, alongside a full-time job. Issues and discussions are
  read and answered, usually within days.

## Pages in this wiki

- **[Docker: Using the image & environment variables](Docker-en)** — how to run the
  published GHCR image, JSON vs. PostgreSQL/MariaDB setups, every relevant environment
  variable, and why building your own image usually isn't necessary
- **[Architecture & Modules](Architecture-and-Modules-en)** — code structure and an
  overview of every module
- **[FAQ](FAQ-en)** — frequently asked questions
- **[Contributing](Contributing-en)** — how to contribute to the project
- **[Preview: What's new in version 1.85 (beta)](Preview-1.85-Beta-en)** — features in beta
  development, not released yet (also in [German](Vorschau-1.85-Beta), [French](Preview-1.85-Beta-fr),
  [Dutch](Preview-1.85-Beta-nl), [Hungarian](Preview-1.85-Beta-hu) and [Estonian](Preview-1.85-Beta-et))
- **[What's new in version 1.84](Preview-1.84-Beta-en)** — released on 15 November 2026

## Related projects

- **[NIS2 Quick-Check](https://github.com/coolstartnow/nis2-quickcheck)** — free NIS2 self-check (10 domains × 5 questions,
  all 27 member states, all 24 EU official languages), runs entirely in the browser.
- **[CRA-Check](https://coolstartnow.github.io/CRA-Check/?lang=en)** ([source](https://github.com/coolstartnow/CRA-Check)) —
  free initial assessment for the **Cyber Resilience Act** (Regulation (EU) 2024/2847): up to 11 questions on scope, exemptions,
  role and product class, with conformity assessment procedure, duties per role and deadlines. A single HTML file, works
  offline, no tracking, all 24 EU official languages. Not legal advice.

Both are standalone, not part of ISMS Builder and not required to use it.

## Important external links

- [README](https://github.com/coolstartnow/isms-builder#readme) — Quick Start, full
  feature list, screenshots
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — detailed module
  documentation (DE/EN/FR/NL/HU/ET), architecture reference, OpenAPI spec
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Roadmap](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
