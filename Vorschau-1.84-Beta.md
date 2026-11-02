# Vorschau: Neues in Version 1.84 (Beta)

*🇩🇪 Deutsch · 🇬🇧 [English](Preview-1.84-Beta-en) · 🇫🇷 [Français](Preview-1.84-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.84-Beta-nl) · 🇭🇺 [Magyar](Preview-1.84-Beta-hu) · 🇪🇪 [Eesti](Preview-1.84-Beta-et)*

> **Stand: 2. November 2026 — Entwicklungsstand `1.84.0-beta.35`. Noch nicht veröffentlicht.**
> Diese Seite beschreibt Funktionen, die in der Beta-Entwicklung sind. Sie stehen **weder im
> veröffentlichten Docker-Image noch in einem Release** zur Verfügung, und es gibt **keinen
> Veröffentlichungstermin**. Umfang, Bezeichnungen und Verhalten können sich bis zum Release
> ändern. Für den Betrieb gilt weiterhin der veröffentlichte Stand (siehe
> [Docker](Docker)).

Alle Texte und Vorlagen sind Vorschläge zum Anpassen — **keine Rechtsberatung** und keine
offiziellen Prüflisten. Fachtexte in Französisch, Niederländisch, Ungarisch und Estnisch sind
eigene Übersetzungen; eine Fachprüfung wird empfohlen.

## Neue Sprache: Estnisch (Eesti)

Neben Deutsch, Englisch, Französisch, Niederländisch und Ungarisch gibt es **Estnisch** als
sechste Sprache. Sie ist in der Beta vollständig umgesetzt:

- **Oberfläche und Server-Meldungen:** alle Texte der Oberfläche (rund 2.700) und der
  Meldungs- und Beschriftungstabellen des Servers.
- **Inhalte:** DSGVO-Vorlagen, DSFA-Vorlagen mit Vorabprüfung, BCM-Vorlagen für BIA, Pläne und
  Übungen, alle 149 Titel des KI-Entwurfs-Katalogs sowie der SoA-/NIS2-Katalog.
- **Dokumentation:** die Anwenderleitfäden der Module liegen auf Estnisch vor
  (`docs/*.et.md`).
- **Demo:** ein eigenes estnisches Demoset mit Länder-Szenarien statt einer reinen
  Übersetzung. Das gilt auch für das ungarische Demoset.
- **Sprachwahl:** Estnisch erscheint auf der Anmeldeseite und in den Sprachauswahlen; die
  Browsersprache `et` wählt es automatisch. Wie bei Französisch, Niederländisch und Ungarisch
  gilt: **eigene Übersetzung, nicht durch Muttersprachler geprüft.**
- **KI-Entwürfe:** Die Sprache der Anfrage ist die Oberflächensprache oder Englisch.

## Lieferanten-Selbstauskunft

- **Fragebogen-Vorlagen** (Lieferanten → Fragebogen-Vorlagen): zwei Kataloge — „Standard“
  (19 Fragen) und „NIS2-Lieferantenprüfung“ (56 Fragen in 13 Abschnitten, gegliedert nach
  Richtlinie (EU) 2022/2555 Art. 20, Art. 21 Abs. 2 a–j und Art. 23; eigene Formulierungen,
  keine offizielle Checkliste). Fragen lassen sich je Vorlage und je Lieferant anpassen,
  als Pflichtfrage markieren und mit einer Anmerkung versehen. Der NIS2-Katalog liegt in
  Deutsch und Englisch vor, andere Sprachen zeigen vorerst Englisch.
- **Sprache, Ansprechpartner, Anschrift:** Beim Anlegen eines Links stehen nur die in den
  Organisationseinstellungen aktivierten Sprachen zur Wahl. Je Fragebogen gibt es einen
  Ansprechpartner (vorbelegt mit dem CISO), die Anschrift der Organisation wird in den
  Organisationseinstellungen gepflegt.
- **PDF-Formular zum Ausfüllen:** Der Fragebogen lässt sich als ausfüllbares PDF
  herunterladen (Logo, Anschrift, Ansprechpartner, Ja/Nein-Felder, Textfelder). Der
  Zugangs-Token steht nicht im PDF.
- **Antworten erfassen:** Antworten, die auf anderem Weg eintreffen (z. B. ausgefülltes
  Formular), lassen sich von Hand erfassen.
- **Getrennter „Briefkasten“ (optional):** Der interne ISMS Builder muss dafür nicht ins
  Internet. Ein eigener kleiner Dienst nimmt die Antworten der Lieferanten entgegen und
  enthält **keine ISMS-Daten**. Der Builder legt Fragebögen dort *ausgehend* ab und holt die
  Antworten *ausgehend* ab. Der Browser des Lieferanten **verschlüsselt die Antworten vor dem
  Senden** (AES-256-GCM; der Schlüssel wird mit RSA-OAEP-256 an den öffentlichen Schlüssel des
  Builders gebunden). Der private Schlüssel bleibt im Builder; der Briefkasten sieht nur
  Chiffretext. Der Briefkasten-Dienst ist ein eigenes Projekt und **noch nicht veröffentlicht**.

## PDF und Druck

- **Schrift wählbar** (Administration → Organisation): Liberation Sans (Standard), Noto Sans,
  DejaVu Sans, eine **eigene Schrift** (Upload) oder die PDF-Standardschrift Helvetica. Die
  mitgelieferten Schriften enthalten die Buchstaben aller 24 EU-Amtssprachen (geprüft anhand
  eigener Buchstabenlisten), sodass z. B. ungarisches ő/ű, polnisches ł oder bulgarische und
  griechische Texte korrekt erscheinen.
- Gilt für alle serverseitig erzeugten PDFs (Dokument-Export, Teilnahmebestätigung,
  Lieferantenformular) **und** für die Druckansichten der Module.
- **Code und Referenzen** (Schreibmaschinenschrift) werden in *Nimbus Mono PS* gesetzt.
  Bei Helvetica bleibt es bei Courier. Beim Hochladen einer eigenen Schrift wird geprüft, ob
  sie das Einbetten in PDFs erlaubt.

## Business Continuity (BCM)

- **Register der ISO-22301-Anforderungen:** Kapitel 4–10 als Baum mit Status, Verantwortlichen,
  Nachweis und Verknüpfungen zu BIA, Plänen und Übungen sowie Abdeckungsleiste. **Der Normtext
  wird nicht mitgeliefert** — ein Administrator importiert ihn aus der lizenzierten Ausgabe.
- **Vorlagen** für BIA (8), Pläne (9, z. B. Cyberangriff/Ransomware, IT-Notfall, Stromausfall,
  Standortausfall, Lieferantenausfall, Pandemie, Krisenkommunikation) und Übungen (6).
- **KI-Entwürfe** für Pläne und Übungen über den gesicherten Dialog (siehe unten).
- Neue Einführung zur ISO 22301 in der Modulanleitung (in eigenen Worten, kein Normtext).

## Datenschutz (DSGVO)

- **DSFA:** neun Vorlagen für typische Verarbeitungen (u. a. Videoüberwachung, Profiling,
  Gesundheitsdaten, biometrische Zugangskontrolle, Hinweisgebersystem, Bewerbermanagement),
  eine Vorabprüfung „Ist eine DSFA nötig?“, ein Prüfablauf mit Stellungnahme des
  Datenschutzbeauftragten vor der Freigabe und eine Druckansicht.
- **Vorlagen** für Verarbeitungsverzeichnis (14), AV-Verträge (12), Datenpannen (10),
  Betroffenenrechte (10) und TOMs (24) in sechs Sprachen (DE, EN, FR, NL, HU, ET). Eine Vorlage füllt das Formular nur
  vor; angelegt wird erst beim Speichern.

## Dokumente und KI-Entwürfe

- **CSV-Export** aller Dokumente und **CSV-Import** mit Vorschau. Der Import legt nur neue
  Entwürfe an und verändert nie vorhandene Dokumente.
- **Platzhalter füllen** auch in eingefügtem Text (`{{COMPANY_NAME}}`, `{{ISMS_OWNER}}`, …
  aus Administration → Organisation).
- **KI-Entwürfe (Policy-Assistent):** zwei Wege im selben Dialog — über die angebundene
  lokale KI (Ollama) oder per „Text kopieren“ mit einer KI nach Wahl. Ein Filter sperrt
  personenbezogene Angaben; Titelliste mit 149 Einträgen.

## Schulungen

- **Dateianhänge** am Schulungsdatensatz (PDF, PNG, JPG, DOCX, XLSX, TXT bis 20 MB; Endung
  und Dateikopf werden geprüft) und **Teilnahmebestätigung als PDF**.

## Demo

- Zwei zusätzliche Demo-Konten für die Trennung von CISO und Datenschutzbeauftragter/m
  (beide ohne Administratorrechte); siehe die Demo-Anleitung im Systemhandbuch.

## Rückmeldungen

Fehler und Wünsche gern über die
[Issues](https://github.com/coolstartnow/isms-builder/issues) oder die
[Discussions](https://github.com/coolstartnow/isms-builder/discussions).

---
© 2026 Claude Hecker
