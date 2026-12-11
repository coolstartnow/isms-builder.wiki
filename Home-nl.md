# ISMS Builder — Wiki

*🇩🇪 [Deutsch](Home) · 🇬🇧 [English](Home-en) · 🇫🇷 [Français](Home-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](Home-hu) · 🇪🇪 [Eesti](Home-et)*

**ISMS Builder** is een **zelf te hosten GRC-platform** (governance, risk & compliance) met een
informatiebeveiligingsmanagementsysteem (ISMS) als kern. Het dekt de volledige nalevingscyclus — van
beleid, risico's, assets, leveranciers, audits en incidenten tot auditbewijs — voor ISO 27001:2022,
NIS2, AVG, BSI IT-Grundschutz, ISO 22301 en andere kaders zoals NIST CSF 2.0 en de HIPAA Security
Rule (met 1.85, in bèta), met kruisverwijzingen ertussen.

**Geen cloud. Geen SaaS-kosten. Uw gegevens blijven op uw eigen server.**

> Ontworpen voor mkb, IT-teams en consultants die een echt GRC-/ISMS-hulpmiddel nodig hebben zonder
> leverancierscontract van vijf cijfers.

> **Beveiligingsrelease 1.84.1 – werk bij.** 1.84.1 is **geen functionele release**: het verhelpt
> beveiligingslekken ([advisories](https://github.com/coolstartnow/isms-builder/security/advisories)) en verdere zwakke plekken (rem op de openbare incidentmelding, geen demogegevens
> in productie, verlopen leverancierslinks) en brengt een veilige updateweg (`update.sh`). Nieuwe functies komen met de volgende functionele
> release. **Werk alleen bij met `update.sh` of via Docker (`docker compose pull && docker compose up -d`)** – pak nooit
> een broncode-ZIP uit over de applicatie en gebruik geen `git pull`, anders overschrijven demobestanden uw gegevens.
> Handleiding: [Bijwerken (vanaf 1.84.1)](https://github.com/coolstartnow/isms-builder/blob/main/docs/module-update.nl.md) ·
> [Release 1.84.1](https://github.com/coolstartnow/isms-builder/releases/tag/v1.84.1)

> **Met 1.85 (bèta):** single sign-on en LDAP, API-tokens en webhooks, NetBox-synchronisatie, een
> te kiezen lokale AI-interface, een auditlog dat manipulatie detecteert en nieuwe control-catalogi —
> zie **[Voorproefje 1.85](Preview-1.85-Beta-nl)**.

## Beoogd gebruik en reikwijdte

Dit project begon als werkinstrument van één ISMS-professional en is vanuit daar gegroeid. Het is
open source omdat het werk voor anderen nuttig kan zijn — niet omdat het een verkapt commercieel
product zou zijn.

- **Waarvoor het is gebouwd**: een klein ISMS-team — vaak één persoon, soms een handvol — dat de
  documentatie van een managementsysteem opstelt en bijhoudt: beleid, risico's, bedrijfsmiddelen,
  beheersmaatregelen, bewijs.
- **Wat het van u verwacht**: zelf hosten betekent dat uitrol, TLS, beveiligingsversterking,
  back-ups, updates, toegangsbeheer en de verplichtingen rond gegevensbescherming voor alles wat u
  opslaat bij u liggen. Het project levert een redelijke standaardconfiguratie, geen beheerde
  dienst.
- **Wat het niet is**: geen gehoste SaaS-dienst, geen commercieel supportcontract, geen SLA, geen
  certificering tegen een norm en geen juridisch advies.
- **Wie het onderhoudt**: één persoon, naast een volledige baan. Issues en discussies worden
  gelezen en beantwoord, meestal binnen enkele dagen.

## Pagina's in deze wiki

- **[Docker: het image gebruiken en omgevingsvariabelen](Docker-nl)** — hoe u het gepubliceerde
  GHCR-image draait, opstellingen met JSON of PostgreSQL/MariaDB, alle relevante
  omgevingsvariabelen en waarom een zelfgebouwd image meestal niet nodig is
- **[Architectuur en modules](Architecture-and-Modules-nl)** — codestructuur en overzicht van elke
  module
- **[FAQ](FAQ-nl)** — veelgestelde vragen
- **[Bijdragen](Contributing-nl)** — hoe u aan het project kunt bijdragen
- **[Voorproefje: nieuw in versie 1.85 (bèta)](Preview-1.85-Beta-nl)** — functies in
  bètaontwikkeling, nog niet gepubliceerd
- **[Nieuw in versie 1.84](Preview-1.84-Beta-nl)** — gepubliceerd op 15 november 2026

## Verwante projecten

- **[NIS2 Quick-Check](https://github.com/coolstartnow/nis2-quickcheck)** — gratis NIS2-zelftest (10 domeinen × 5 vragen,
  alle 27 lidstaten, alle 24 officiële EU-talen), draait volledig in de browser.
- **[CRA-Check](https://coolstartnow.github.io/CRA-Check/?lang=nl)** ([broncode](https://github.com/coolstartnow/CRA-Check)) —
  gratis eerste inschatting voor de **Cyber Resilience Act** (Verordening (EU) 2024/2847): tot 11 vragen over toepassingsgebied,
  uitzonderingen, rol en productklasse, met conformiteitsbeoordelingsprocedure, plichten per rol en termijnen. Eén HTML-bestand,
  offline bruikbaar, geen tracking, alle 24 officiële EU-talen. Geen juridisch advies.

Beide zijn zelfstandig, geen onderdeel van ISMS Builder en niet nodig om het te gebruiken.

## Belangrijke externe links

- [README](https://github.com/coolstartnow/isms-builder#readme) — snelstart, volledige
  functielijst, schermafbeeldingen
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — uitgebreide
  moduledocumentatie (DE/EN/FR/NL/HU/ET), architectuurreferentie, OpenAPI-specificatie
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Roadmap](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
