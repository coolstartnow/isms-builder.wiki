# FAQ

*[🇬🇧 English version](FAQ-en)*

### Ist ISMS Builder ein gehosteter Dienst?

Nein. ISMS Builder ist ausschließlich selbst gehostet — keine Cloud, keine SaaS-Gebühren,
kein Managed Service. Deployment, TLS, Härtung, Backups, Updates und Zugriffskontrolle
liegen bei dir. Siehe [Home](Home) für den vollständigen Einsatzbereich.

### Ersetzt ISMS Builder eine Zertifizierung oder Rechtsberatung?

Nein. Das Tool hilft, die Arbeit an ISO 27001, NIS2, DSGVO/GDPR und BSI IT-Grundschutz zu
organisieren und zu belegen — die eigentliche Bewertung bleibt Sache von dir und deinem
Auditor.

### Wie starte ich am schnellsten?

Am einfachsten über das fertige Docker-Image, siehe [Docker: Image nutzen &
Umgebungsvariablen](Docker). Für eine lokale Node.js-Installation ohne Docker:

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env
npm start
```

Login mit `admin@example.com` / `adminpass` — Passwort danach sofort ändern.

### Warum sind die ISO-27001-Controls nicht enthalten?

Weil ISO 27001, ISO 9000 und ISO 9001 urheberrechtlich geschützte Standards sind, die
nicht ohne Lizenz weiterverbreitet werden dürfen. BSI IT-Grundschutz, NIS2, EUCS, EU AI
Act und CRA sind dagegen vollständig vorinstalliert, weil sie auf öffentlich verfügbaren
Rechtstexten basieren. Details: [Architektur & Module](Architektur-und-Module).

### Wie gehe ich von Demo-Daten auf echten Produktivbetrieb über?

Mit dem interaktiven Produktions-Vorbereitungstool statt einer Neuinstallation — es
entfernt Demo-/Testinhalte modulweise (oder alle auf einmal), ohne bereits eingegebene
echte Daten zu löschen, und legt vorher immer ein Backup an:

```bash
bash stop.sh
node scripts/prepare-production.js
bash start.sh
```

### Wo finde ich Fehler-/Sicherheitsmeldungen?

Normale Bugs/Feature-Wünsche als [GitHub Issue](https://github.com/coolstartnow/isms-builder/issues).
**Sicherheitslücken bitte nicht öffentlich melden** — dafür gibt es [Private Vulnerability
Reporting](https://github.com/coolstartnow/isms-builder/security/advisories/new), Details
in [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md).

### Wer pflegt das Projekt, und wie schnell wird reagiert?

Eine Person, neben einer Vollzeitstelle. Issues und Diskussionen werden meist innerhalb
weniger Tage beantwortet, Sicherheitsmeldungen priorisiert. Für feste Timelines oder
garantierte Reaktionszeiten ist ein kommerzieller Anbieter die ehrliche Empfehlung.
