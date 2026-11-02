# Voorproefje: nieuw in versie 1.84 (bèta)

*🇩🇪 [Deutsch](Vorschau-1.84-Beta) · 🇬🇧 [English](Preview-1.84-Beta-en) · 🇫🇷 [Français](Preview-1.84-Beta-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](Preview-1.84-Beta-hu) · 🇪🇪 [Eesti](Preview-1.84-Beta-et)*

> **Stand: 2 november 2026 — ontwikkelversie `1.84.0-beta.35`. Nog niet gepubliceerd.**
> Deze pagina beschrijft functies die in bètaontwikkeling zijn. Ze zijn **niet beschikbaar in
> het gepubliceerde Docker-image of in een release**, en er is **geen publicatiedatum**. Omvang,
> namen en gedrag kunnen vóór de release nog veranderen. Voor productiegebruik geldt nog steeds
> de gepubliceerde versie (zie [Docker](Docker-en)).

Alle teksten en sjablonen zijn voorstellen om aan te passen — **geen juridisch advies** en geen
officiële controlelijsten. Vakteksten in het Frans, Nederlands, Hongaars en Ests zijn eigen
vertalingen; een vakinhoudelijke controle wordt aanbevolen.

## Nieuwe taal: Ests (Eesti)

Naast Duits, Engels, Frans, Nederlands en Hongaars is **Ests** beschikbaar als zesde taal. Het is
in de bèta volledig uitgewerkt:

- **Interface en servermeldingen:** alle interfaceteksten (ongeveer 2.700) en de meldingen- en
  labeltabellen van de server.
- **Inhoud:** AVG-sjablonen, DPIA-sjablonen met voortoets, sjablonen voor bedrijfscontinuïteit
  (BIA, plannen en oefeningen), alle 149 titels van de AI-conceptcatalogus en de SoA-/NIS2-catalogus.
- **Documentatie:** de gebruikershandleidingen van de modules zijn in het Ests beschikbaar
  (`docs/*.et.md`).
- **Demo:** een eigen Estse demoset met landspecifieke scenario's in plaats van een gewone
  vertaling. Hetzelfde geldt voor de Hongaarse demoset.
- **Taalkeuze:** Ests verschijnt op de inlogpagina en in de taalkeuzes; de browsertaal `et`
  selecteert het automatisch. Net als bij Frans, Nederlands en Hongaars geldt: **eigen vertaling,
  niet gecontroleerd door moedertaalsprekers.**
- **AI-concepten:** de taal van het verzoek is de interfacetaal of Engels.

## Zelfbeoordeling van leveranciers

- **Vragenlijstsjablonen** (Leveranciers → Vragenlijstsjablonen): twee catalogi — "Standaard"
  (19 vragen) en "NIS2-leverancierstoets" (56 vragen in 13 onderdelen, opgebouwd volgens Richtlijn
  (EU) 2022/2555, art. 20, art. 21, lid 2, onder a) tot en met j), en art. 23; eigen formuleringen,
  geen officiële controlelijst). Vragen kunnen per sjabloon en per leverancier worden aangepast,
  als verplicht worden gemarkeerd en van een opmerking worden voorzien. De NIS2-catalogus is
  beschikbaar in het Duits en Engels; andere talen tonen voorlopig Engels.
- **Taal, contactpersoon, adres:** bij het aanmaken van een link worden alleen de in de
  organisatie-instellingen geactiveerde talen aangeboden. Elke vragenlijst heeft een
  contactpersoon (standaard de CISO); het adres van de organisatie wordt in de
  organisatie-instellingen beheerd.
- **Invulbaar pdf-formulier:** de vragenlijst kan als invulbare pdf worden gedownload (logo,
  adres, contactpersoon, ja/nee-velden, tekstvelden). Het toegangstoken staat niet in de pdf.
- **Antwoorden handmatig invoeren:** antwoorden die op een andere manier binnenkomen (bijv. een
  ingevuld formulier) kunnen met de hand worden ingevoerd.
- **Aparte "brievenbus" (optioneel):** de interne ISMS Builder hoeft hiervoor niet aan het
  internet te worden blootgesteld. Een aparte kleine dienst ontvangt de antwoorden van de
  leveranciers en bevat **geen ISMS-gegevens**. De builder plaatst vragenlijsten daar *uitgaand*
  en haalt de antwoorden *uitgaand* op. De browser van de leverancier **versleutelt de antwoorden
  vóór het verzenden** (AES-256-GCM; de sleutel wordt met RSA-OAEP-256 ingepakt voor de publieke
  sleutel van de builder). De privésleutel blijft in de builder; de brievenbus ziet alleen
  versleutelde tekst. Deze dienst is een apart project en **nog niet gepubliceerd**.

## Pdf en afdrukken

- **Lettertype naar keuze** (Beheer → Organisatie): Liberation Sans (standaard), Noto Sans,
  DejaVu Sans, een **eigen lettertype** (upload) of het standaard pdf-lettertype Helvetica. De
  meegeleverde lettertypen bevatten de letters van alle 24 officiële EU-talen (gecontroleerd aan
  de hand van eigen letterlijsten), zodat bijv. Hongaarse ő/ű, Poolse ł of Bulgaarse en Griekse
  tekst correct worden weergegeven.
- Geldt voor alle door de server gemaakte pdf's (documentexport, deelnamebevestiging,
  leveranciersformulier) **en** voor de afdrukweergaven van de modules.
- **Code en verwijzingen** (schrijfmachinestijl) worden in *Nimbus Mono PS* gezet. Bij Helvetica
  blijft Courier gebruikt. Bij het uploaden van een eigen lettertype controleert de server of het
  insluiten in pdf's is toegestaan.

## Bedrijfscontinuïteit (BCM)

- **Register van ISO 22301-eisen:** hoofdstuk 4 t/m 10 als boom met status, verantwoordelijken,
  bewijs en koppelingen naar BIA, plannen en oefeningen, plus een dekkingsbalk. **De normtekst
  wordt niet meegeleverd** — een beheerder importeert die uit de gelicentieerde uitgave.
- **Sjablonen** voor BIA (8), plannen (9, bijv. cyberaanval/ransomware, IT-noodgeval,
  stroomuitval, uitval van een locatie, uitval van een leverancier, pandemie,
  crisiscommunicatie) en oefeningen (6).
- **AI-concepten** voor plannen en oefeningen via het beveiligde dialoogvenster (zie hieronder).
- Nieuwe inleiding op ISO 22301 in de modulehandleiding (in eigen woorden, zonder normtekst).

## Gegevensbescherming (AVG)

- **DPIA:** negen sjablonen voor typische verwerkingen (bijv. cameratoezicht, profilering,
  gezondheidsgegevens, biometrische toegangscontrole, meldsysteem voor klokkenluiders, werving),
  een voortoets "is een DPIA nodig?", een beoordelingsstap met het advies van de functionaris
  gegevensbescherming vóór goedkeuring, en een afdrukweergave.
- **Sjablonen** voor het register van verwerkingsactiviteiten (14), verwerkersovereenkomsten (12),
  datalekken (10), rechten van betrokkenen (10) en TOMs (24) in zes talen (DE, EN, FR, NL, HU,
  ET). Een sjabloon vult het formulier alleen vooraf in; er wordt niets aangemaakt totdat u
  opslaat.

## Documenten en AI-concepten

- **CSV-export** van alle documenten en **CSV-import** met voorbeeldweergave. De import maakt
  alleen nieuwe concepten aan en wijzigt nooit bestaande documenten.
- **Plaatshouders invullen** ook in geplakte tekst (`{{COMPANY_NAME}}`, `{{ISMS_OWNER}}`, … uit
  Beheer → Organisatie).
- **AI-concepten (beleidsassistent):** twee wegen in hetzelfde dialoogvenster — via de gekoppelde
  lokale AI (Ollama) of via "Tekst kopiëren" naar een AI naar keuze. Een filter blokkeert
  persoonsgegevens; de titellijst telt 149 items.

## Training

- **Bijlagen** bij trainingsgegevens (PDF, PNG, JPG, DOCX, XLSX, TXT tot 20 MB; extensie en
  bestandskop worden gecontroleerd) en een **deelnamebevestiging als pdf**.

## Demo

- Twee extra demoaccounts om de CISO te scheiden van de functionaris gegevensbescherming (beide
  zonder beheerdersrechten); zie de demohandleiding in het systeemhandboek.

## Feedback

Fouten en wensen zijn welkom via
[Issues](https://github.com/coolstartnow/isms-builder/issues) of
[Discussions](https://github.com/coolstartnow/isms-builder/discussions).

---
© 2026 Claude Hecker
