# FAQ

*🇩🇪 [Deutsch](FAQ) · 🇬🇧 [English](FAQ-en) · 🇫🇷 [Français](FAQ-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](FAQ-hu) · 🇪🇪 [Eesti](FAQ-et)*

### Is ISMS Builder een gehoste dienst?

Nee. ISMS Builder is uitsluitend zelf te hosten — geen cloud, geen SaaS-kosten, geen beheerde
dienst. Uitrol, TLS, beveiligingsversterking, back-ups, updates en toegangsbeheer liggen bij u. Zie
[Home](Home-nl) voor het volledige beoogde gebruik en de reikwijdte.

### Is ISMS Builder een GRC-tool?

Ja. Naast de ISMS-kern (beleid, VvT/SoA, risico's, assets, maatregelen) dekt het governance
(directiebeoordelingen, beleidsbevestigingen, auditprogramma's), risico (risicoregister, BIA,
leveranciers) en compliance (meerdere kaders met kruisverwijzingen, AVG, NIS2-meldtermijnen,
auditbewijs). Met 1.85 (bèta) komen NIST CSF 2.0, de HIPAA Security Rule en een auditlog dat
manipulatie detecteert erbij.

### Is ISMS Builder multi-tenant?

Op dit moment niet. Eén installatie bedient één organisatie; een concernstructuur (holding en
dochters) wordt met *Entiteiten* weergegeven. Meerdere organisaties — bijvoorbeeld de klanten van
een consultant — draaien in aparte instanties, bijv. elk een Docker-container met een eigen
gegevensmap.

### Kan ik offline werken, bijv. onderweg?

Ja, met de Android-app: die werkt offline en synchroniseert via wifi of een bestandsbundel met de
server (mobiele sync, vereist `STORAGE_BACKEND=json`). De app is nog niet openbaar uitgebracht.

### Vervangt ISMS Builder een certificering of juridisch advies?

Nee. Het hulpmiddel helpt het werk richting ISO 27001, NIS2, AVG en BSI IT-Grundschutz te
organiseren en aan te tonen — de eigenlijke beoordeling blijft aan u en uw auditor.

### Wat is de snelste manier om te beginnen?

Het eenvoudigst met het gepubliceerde Docker-image, zie [Docker: het image gebruiken en
omgevingsvariabelen](Docker-nl). Voor een lokale Node.js-installatie zonder Docker:

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # set JWT_SECRET to a long random value: openssl rand -hex 32
npm start
```

Meld u aan met `admin@example.com` / `adminpass` — wijzig het wachtwoord meteen. Met
`NODE_ENV=production` (altijd het geval in het Docker-image) start de server sinds 1.80.1 niet met
een ontbrekend, kort of voorbeeld-`JWT_SECRET`.

### Waarom zijn de ISO 27001-beheersmaatregelen niet meegeleverd?

Omdat ISO 27001, ISO 9000 en ISO 9001 auteursrechtelijk beschermde normen zijn die zonder licentie
niet mogen worden herdistribueerd. BSI IT-Grundschutz, NIS2, EUCS, de EU-AI-verordening en de CRA
zijn in plaats daarvan volledig voorgeïnstalleerd, omdat ze op openbaar beschikbare wetgeving
berusten. Details: [Architectuur en modules](Architecture-and-Modules-nl).

### Hoe stap ik van demogegevens over op echt productiegebruik?

Dat doet u niet: **demo en productie worden nooit gemengd.** Productie is altijd een **verse
installatie** — zet een nieuwe instantie op (`STORAGE_BACKEND=json` is de aanbevolen standaard),
maak uw eigen beheerder aan en stel uw eigen geheimen in. *Demo Reset* en *Demo Import* zijn
functies van de demo-instantie en geen hulpmiddel voor back-up, herstel of migratie; *Demo Import*
werkt alleen met `STORAGE_BACKEND=json`. Om een bestaande JSON-instantie naar SQLite, MariaDB of
PostgreSQL over te zetten, gebruikt u `node tools/migrate-json-to-knex.js` (stappen in de sectie
"Umstellung" van
[`docs/ISMS-build-documentation.md`](https://github.com/coolstartnow/isms-builder/blob/main/docs/ISMS-build-documentation.md)).

### Waar meld ik bugs of beveiligingsproblemen?

Gewone bugs en functiewensen als [GitHub Issue](https://github.com/coolstartnow/isms-builder/issues).
**Meld beveiligingsproblemen niet openbaar** — gebruik in plaats daarvan het [privé melden van
kwetsbaarheden](https://github.com/coolstartnow/isms-builder/security/advisories/new); details in
[SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md).

### Wie onderhoudt het project en hoe snel is de reactietijd?

Eén persoon, naast een volledige baan. Issues en discussies worden meestal binnen enkele dagen
beantwoord; beveiligingsmeldingen krijgen voorrang. Voor vaste termijnen of gegarandeerde
reactietijden is een commerciële leverancier het eerlijke advies.
