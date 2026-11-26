# FAQ

*🇩🇪 Deutsch · 🇬🇧 [English](FAQ-en) · 🇫🇷 [Français](FAQ-fr) · 🇳🇱 [Nederlands](FAQ-nl) · 🇭🇺 [Magyar](FAQ-hu) · 🇪🇪 [Eesti](FAQ-et)*

### Ist ISMS Builder ein gehosteter Dienst?

Nein. ISMS Builder ist ausschließlich selbst gehostet — keine Cloud, keine SaaS-Gebühren,
kein Managed Service. Deployment, TLS, Härtung, Backups, Updates und Zugriffskontrolle
liegen bei dir. Siehe [Home](Home) für den vollständigen Einsatzbereich.

### Ist der ISMS Builder ein GRC-Tool?

Ja. Neben dem ISMS-Kern (Richtlinien, SoA, Risiken, Assets, Maßnahmen) deckt er Governance
(Managementbewertungen, Richtlinien-Bestätigungen, Auditprogramme), Risiko (Risikoregister, BIA,
Lieferanten) und Compliance ab (mehrere Rahmenwerke mit Querverweisen, DSGVO, NIS2-Meldefristen,
Audit-Nachweise). Mit 1.85 (Beta) kommen NIST CSF 2.0, die HIPAA Security Rule und ein
manipulationserkennendes Audit-Log dazu.

### Ist der ISMS Builder mandantenfähig?

Derzeit nicht. Eine Installation dient einer Organisation; eine Konzernstruktur (Holding und
Tochtergesellschaften) bilden die *Gesellschaften* ab. Mehrere Organisationen — etwa die Kunden
eines Beraters — laufen in getrennten Instanzen, z. B. je ein Docker-Container mit eigenem
Datenverzeichnis.

### Kann ich offline arbeiten, z. B. auf Reisen?

Ja, mit der Android-App: Sie arbeitet offline und gleicht sich über WLAN oder ein Dateibündel mit
dem Server ab (Mobile-Sync, setzt `STORAGE_BACKEND=json` voraus). Die App ist noch nicht öffentlich
veröffentlicht.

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
cp .env.example .env     # JWT_SECRET auf einen langen Zufallswert setzen: openssl rand -hex 32
npm start
```

Login mit `admin@example.com` / `adminpass` — Passwort danach sofort ändern. Mit `NODE_ENV=production` (im Docker-Image immer der Fall) startet der Server seit 1.80.1 nicht mit einem fehlenden, zu kurzen oder Platzhalter-`JWT_SECRET`.

### Warum sind die ISO-27001-Controls nicht enthalten?

Weil ISO 27001, ISO 9000 und ISO 9001 urheberrechtlich geschützte Standards sind, die
nicht ohne Lizenz weiterverbreitet werden dürfen. BSI IT-Grundschutz, NIS2, EUCS, EU AI
Act und CRA sind dagegen vollständig vorinstalliert, weil sie auf öffentlich verfügbaren
Rechtstexten basieren. Details: [Architektur & Module](Architektur-und-Module).

### Wie gehe ich von Demo-Daten auf echten Produktivbetrieb über?

Gar nicht: **Demo und Produktiv werden nie vermischt.** Produktiv ist immer eine **frische
Installation** — neue Instanz aufsetzen (`STORAGE_BACKEND=json` ist der empfohlene Standard),
eigenen Administrator anlegen und eigene Secrets setzen. *Demo-Reset* und *Demo-Import*
gehören zur Demo-Instanz und sind kein Backup-, Restore- oder Migrationswerkzeug;
*Demo-Import* funktioniert nur mit `STORAGE_BACKEND=json`. Wer eine bestehende JSON-Instanz
auf SQLite, MariaDB oder PostgreSQL umstellen will, nutzt `node tools/migrate-json-to-knex.js`
(Schritte im Abschnitt „Umstellung“ der
[`docs/ISMS-build-documentation.md`](https://github.com/coolstartnow/isms-builder/blob/main/docs/ISMS-build-documentation.md)).

### Wo finde ich Fehler-/Sicherheitsmeldungen?

Normale Bugs/Feature-Wünsche als [GitHub Issue](https://github.com/coolstartnow/isms-builder/issues).
**Sicherheitslücken bitte nicht öffentlich melden** — dafür gibt es [Private Vulnerability
Reporting](https://github.com/coolstartnow/isms-builder/security/advisories/new), Details
in [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md).

### Wer pflegt das Projekt, und wie schnell wird reagiert?

Eine Person, neben einer Vollzeitstelle. Issues und Diskussionen werden meist innerhalb
weniger Tage beantwortet, Sicherheitsmeldungen priorisiert. Für feste Timelines oder
garantierte Reaktionszeiten ist ein kommerzieller Anbieter die ehrliche Empfehlung.
