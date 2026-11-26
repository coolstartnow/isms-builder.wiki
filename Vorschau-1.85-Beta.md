# Vorschau: Neues in Version 1.85 (Beta)

*🇩🇪 Deutsch · 🇬🇧 [English](Preview-1.85-Beta-en) · 🇫🇷 [Français](Preview-1.85-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.85-Beta-nl) · 🇭🇺 [Magyar](Preview-1.85-Beta-hu) · 🇪🇪 [Eesti](Preview-1.85-Beta-et)*

> **Stand: 26. November 2026 — Entwicklungsstand `1.85.0-beta.13`. Noch nicht veröffentlicht.**
> Diese Seite beschreibt Funktionen in der Beta-Entwicklung. Sie stehen **weder im veröffentlichten
> Docker-Image noch in einem Release** zur Verfügung, und es gibt **keinen Veröffentlichungstermin**.
> Umfang, Bezeichnungen und Verhalten können sich bis zum Release ändern. Für den Betrieb gilt der
> veröffentlichte Stand (siehe [Docker](Docker)).

Mit 1.85 wird der ISMS Builder vom ISMS-Werkzeug zur **GRC-Plattform** (Governance, Risk &
Compliance): Er bindet die Systeme ringsum an, führt ein manipulationserkennendes Audit-Log und
liefert weitere Control-Kataloge mit Querverweisen zwischen den Rahmenwerken.

## Anmeldung: Single Sign-On und LDAP / Active Directory

- **OpenID Connect** (Microsoft Entra ID, Keycloak, Authentik, Okta, Dex u. a.): Authorization Code
  Flow mit PKCE, state und nonce. Konten entstehen bei der ersten Anmeldung; Rolle und Funktionen
  (CISO, DSB …) kommen aus den Gruppen und werden bei jeder Anmeldung angeglichen. Optional
  Abmeldung auch beim Identitätsanbieter.
- **LDAP / Active Directory** auf der normalen Anmeldeseite. TLS ist Pflicht (ldaps:// oder
  StartTLS, Zertifikatsprüfung immer an, eigene CA möglich). Passwörter werden nie gespeichert.
- Lokale Konten werden nie übernommen. „Lokale Anmeldung ausblenden“ geht nur nach einem
  erfolgreichen Test der Quelle; für den Notfall gibt es ein Kommandozeilen-Werkzeug.

## Automatisierung: API-Tokens und Webhooks

- **API-Tokens** für n8n, Make, Node-RED oder eigene Skripte: Rechte je Modul, Ablaufdatum Pflicht
  (höchstens ein Jahr), optionale IP-Liste, Widerruf, Ratenbegrenzung. Administration, Benutzer,
  Einstellungen, Export, SSO/LDAP und 2FA sind mit einem Token nie erreichbar.
- **Webhooks** für Vorfälle, Maßnahmen, Risiken, freigegebene Dokumente, Feststellungen,
  Lieferanten-Selbstauskünfte und NetBox-Fehler: keine Personendaten in der Nutzlast,
  HMAC-Signatur mit Zeitstempel, Wiederholungen, Zustellprotokoll. Ziele auf localhost,
  Link-local- und Cloud-Metadaten-Adressen sind gesperrt.
- Praxisbeispiel in der Anleitung: Ersteinschätzung neuer Datenschutz-Vorfälle mit n8n und einer
  **lokal betriebenen** KI.

## Integrationen

- **NetBox** (nur lesend): Geräte und optional virtuelle Maschinen werden zu Assets.
  ISMS-Bewertungen werden nie überschrieben; Objekte, die in NetBox fehlen, werden markiert, nie
  gelöscht.
- **KI-Schnittstelle wählbar:** Ollama oder ein OpenAI-kompatibler Server (llama.cpp, LM Studio,
  vLLM, LocalAI, Open WebUI …), mit Verbindungstest.
- Alle Integrationen liegen unter **Admin → Integrationen** in Unter-Reitern, deren
  Reihenfolge sich einstellen lässt.

## Nachweisschutz (manipulationserkennendes Audit-Log)

- Eine bewusste, unumkehrbare Admin-Aktion. Danach geht jeder Audit-Eintrag in eine
  **HMAC-SHA256-Kette** mit versiegelten Abschnitten; das Vernichten von Nachweisen (Log leeren,
  Demo-Reset, endgültiges Löschen) ist gesperrt.
- Prüfung in der Oberfläche, bei jedem Start und ohne Anmeldung über die Kommandozeile. Befunde
  werden mit Fundstelle angezeigt, eine Beweiskopie wird automatisch angelegt.
- Bei MariaDB oder PostgreSQL lässt sich der Anwendung das Recht entziehen, die Kette zu ändern;
  die Befehle der Anleitung sind im Lab erprobt.
- Er **erkennt** Änderungen, er verhindert sie nicht. Kein Zertifikat und keine Rechtsberatung.

## Mehr Rahmenwerke, mit Querverweisen

Alle mitgelieferten Kataloge sind **standardmäßig aus** und werden je Installation eingeschaltet.

| Katalog | Umfang | Quelle / Lizenz |
|---|---|---|
| NIST CSF 2.0 | 106 Unterkategorien, Umsetzungsbeispiele, Informative References von NIST; **Querverweise zu ISO/IEC 27001:2022 Anhang A in beide Richtungen** | NIST CSWP 29, Republished courtesy of NIST |
| HIPAA Security Rule | 45 CFR §§ 164.308–164.316: 22 Standards, 43 Umsetzungsvorgaben (Required/Addressable) | US-Bundesrecht |
| Australien ISM / Essential Eight | 1.066 Controls (Profil OFFICIAL) / 126 Controls (Reifegrade 1–3) | ASD, CC BY 4.0 |
| EU NIS2-Durchführungsverordnung 2024/2690 | 53 Anforderungen in den amtlichen Fassungen de/en/fr/nl/hu/et | EUR-Lex |
| Ungarn MK rendelet 7/2024 | 572 Anforderungsgruppen nach Sicherheitsklasse | amtlicher ungarischer Text; englische Kurztitel eigene Übersetzung |

Quelle, Fassung, Lizenz und Namensnennung stehen bei jedem Katalog. ISO-Texte werden weiterhin
nie mitgeliefert; Sie importieren Ihre lizenzierte Ausgabe.

## Außerdem neu

- Hinweis auf der Anmeldeseite zu neuen Funktionen, die Administratoren einrichten sollten.
- Assets im Papierkorb, Filter nach Herkunft; der Scanner-Import heißt jetzt „Greenbone/OpenVAS“.
- Neue Anleitungen in sechs Sprachen: SSO und LDAP, API-Tokens und Webhooks, Nachweisschutz,
  SoA-Controls und Dateiformate, Fehlersuche bei Anmeldung und Integrationen.

## Gut zu wissen vor dem Update (sobald 1.85 erscheint)

- Datenbankänderungen erfolgen automatisch und nur hinzufügend.
- Auch bei SQLite, MariaDB oder PostgreSQL das **Datenverzeichnis** sichern: API-Tokens, Webhooks,
  Logo, Sync-Konten und Sitzungen liegen immer dort.
- `OLLAMA_HOST`, `OLLAMA_PORT` und `OLLAMA_MODEL` werden nicht mehr gelesen; die KI unter
  Integrationen → KI einstellen oder `OLLAMA_URL` setzen.
- Der Nachweisschutz wird durch das Update nicht eingeschaltet.

Alle Einzelheiten: [CHANGELOG](https://github.com/coolstartnow/isms-builder/blob/main/CHANGELOG.md)
(nach dem Release) und die Modul-Anleitungen in [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

---
© 2026 Claude Hecker
