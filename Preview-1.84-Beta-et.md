# Eelvaade: uuendused versioonis 1.84 (beeta)

*🇩🇪 [Deutsch](Vorschau-1.84-Beta) · 🇬🇧 [English](Preview-1.84-Beta-en) · 🇫🇷 [Français](Preview-1.84-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.84-Beta-nl) · 🇭🇺 [Magyar](Preview-1.84-Beta-hu) · 🇪🇪 Eesti*

> **Seis: 2. november 2026 — arendusversioon `1.84.0-beta.35`. Pole veel avaldatud.**
> See leht kirjeldab beetaarenduses olevaid funktsioone. Need **ei ole saadaval avaldatud Dockeri
> tõmmises ega üheski väljalaskes** ja **väljalaskekuupäeva pole**. Maht, nimetused ja käitumine
> võivad enne väljalaset muutuda. Tootmiskasutuses kehtib endiselt avaldatud versioon (vt
> [Docker](Docker-en)).

Kõik tekstid ja mallid on kohandamiseks mõeldud ettepanekud — **mitte õigusnõu** ega ametlikud
kontrollnimekirjad. Prantsuse, hollandi, ungari ja eesti keele erialatekstid on meie enda tõlked;
soovitatav on erialane ülevaatus.

## Uus keel: eesti keel (Eesti)

Saksa, inglise, prantsuse, hollandi ja ungari keele kõrval on kuuenda keelena saadaval **eesti
keel**. Beetas on see täielikult realiseeritud:

- **Kasutajaliides ja serveriteated:** kõik kasutajaliidese tekstid (umbes 2700) ning serveri
  teadete ja siltide tabelid.
- **Sisu:** GDPR-i mallid, mõjuhinnangu mallid eelkontrolliga, talitluspidevuse mallid (BIA,
  kavad ja harjutused), tehisintellekti mustandikataloogi kõik 149 pealkirja ning SoA/NIS2
  kataloog.
- **Dokumentatsioon:** moodulite kasutusjuhendid on olemas eesti keeles (`docs/*.et.md`).
- **Demo:** oma eestikeelne demokomplekt riigispetsiifiliste stsenaariumidega, mitte pelgalt
  tõlge. Sama kehtib ungari demokomplekti kohta.
- **Keelevalik:** eesti keel ilmub sisselogimislehele ja keelevaliku loenditesse; brauseri keel
  `et` valib selle automaatselt. Nagu prantsuse, hollandi ja ungari keele puhul:
  **oma tõlge, emakeelsed kõnelejad pole seda üle vaadanud.**
- **TI-mustandid:** päringu keel on kasutajaliidese keel või inglise keel.

## Tarnijate enesehindamine

- **Küsimustiku mallid** (Tarnijad → Küsimustiku mallid): kaks kataloogi — „Standard“ (19
  küsimust) ja „NIS2 tarnijate kontroll“ (56 küsimust 13 jaos, üles ehitatud direktiivi (EL)
  2022/2555 artikli 20, artikli 21 lõike 2 punktide a–j ja artikli 23 järgi; oma sõnastus, mitte
  ametlik kontrollnimekiri). Küsimusi saab kohandada malli ja tarnija kaupa, märkida kohustuslikuks
  ning lisada märkus. NIS2 kataloog on saadaval saksa ja inglise keeles; muudes keeltes kuvatakse
  esialgu inglise keelt.
- **Keel, kontaktisik, aadress:** lingi loomisel pakutakse ainult organisatsiooni seadetes
  lubatud keeli. Igal küsimustikul on kontaktisik (vaikimisi infoturbejuht, CISO);
  organisatsiooni aadressi hallatakse organisatsiooni seadetes.
- **Täidetav PDF-vorm:** küsimustiku saab alla laadida täidetava PDF-ina (logo, aadress,
  kontaktisik, jah/ei-väljad, tekstiväljad). Juurdepääsutõend (token) ei ole PDF-is.
- **Vastuste käsitsi sisestamine:** muul teel saabunud vastuseid (nt täidetud vormi) saab käsitsi
  sisestada.
- **Eraldi „postkast“ (valikuline):** sisemist ISMS Builderit ei pea selleks internetti
  avama. Eraldi väike teenus võtab tarnijate vastused vastu ega sisalda **ühtegi ISMS-i
  andmeid**. Builder paneb küsimustikud sinna *väljuva* ühendusega ja toob vastused *väljuva*
  ühendusega ära. Tarnija brauser **krüpteerib vastused enne saatmist** (AES-256-GCM; võti
  pakitakse RSA-OAEP-256-ga builderi avaliku võtme jaoks). Privaatvõti jääb builderisse;
  postkast näeb ainult krüptitud teksti. Teenus on eraldi projekt ja **pole veel avaldatud**.

## PDF ja printimine

- **Valitav kirjatüüp** (Haldus → Organisatsioon): Liberation Sans (vaikimisi), Noto Sans,
  DejaVu Sans, **oma kirjatüüp** (üleslaadimine) või PDF-i standardkirjatüüp Helvetica.
  Kaasasolevad kirjatüübid sisaldavad kõigi 24 ELi ametliku keele tähti (kontrollitud oma
  tähenimekirjade järgi), nii et nt ungari ő/ű, poola ł ning bulgaaria ja kreeka tekst kuvatakse
  õigesti.
- Kehtib kõigile serveris loodud PDF-idele (dokumentide eksport, osalemise kinnitus, tarnija
  vorm) **ning** moodulite prindivaadetele.
- **Kood ja viited** (kirjutusmasina stiil) seatakse kirjatüübiga *Nimbus Mono PS*. Helvetica
  korral jääb kasutusele Courier. Oma kirjatüübi üleslaadimisel kontrollib server, kas see lubab
  PDF-i põimimist.

## Talitluspidevus (BCM)

- **ISO 22301 nõuete register:** peatükid 4–10 puuna koos oleku, vastutajate, tõendi ning
  seostega BIA-de, kavade ja harjutustega, lisaks katvusriba. **Standardi teksti ei levitata** —
  administraator impordib selle litsentseeritud väljaandest.
- **Mallid** BIA-dele (8), kavadele (9, nt küberrünnak/lunavara, IT-hädaolukord, elektrikatkestus,
  asukoha väljalangemine, tarnija väljalangemine, pandeemia, kriisikommunikatsioon) ja
  harjutustele (6).
- **TI-mustandid** kavadele ja harjutustele turvalise dialoogi kaudu (vt allpool).
- Uus sissejuhatus ISO 22301-sse mooduli juhendis (oma sõnadega, ilma standardi tekstita).

## Andmekaitse (GDPR)

- **Mõjuhinnang (DPIA):** üheksa malli tüüpilistele töötlemistele (nt videovalve, profileerimine,
  terviseandmed, biomeetriline juurdepääsukontroll, väärtegudest teavitamise süsteem, töölevõtt),
  eelkontroll „kas mõjuhinnang on vajalik?“, ülevaatusetapp andmekaitsespetsialisti arvamusega
  enne kinnitamist ning prindivaade.
- **Mallid** töötlemistoimingute registrile (14), volitatud töötleja lepingutele (12),
  isikuandmetega seotud rikkumistele (10), andmesubjekti õigustele (10) ja TOM-idele (24) kuues
  keeles (DE, EN, FR, NL, HU, ET). Mall täidab vormi vaid ette; midagi ei looda enne, kui salvestate.

## Dokumendid ja TI-mustandid

- Kõigi dokumentide **CSV-eksport** ja **CSV-import** eelvaatega. Import loob ainult uusi
  mustandeid ega muuda kunagi olemasolevaid dokumente.
- **Täida kohatäitjad** ka kleebitud tekstis (`{{COMPANY_NAME}}`, `{{ISMS_OWNER}}`, … võetakse
  jaotisest Haldus → Organisatsioon).
- **TI-mustandid (poliitikaassistent):** kaks teed samas dialoogis — ühendatud kohaliku TI
  (Ollama) kaudu või nupuga „Kopeeri tekst“ endale sobivasse TI-sse. Filter blokeerib
  isikuandmed; pealkirjade loendis on 149 kirjet.

## Koolitus

- **Manused** koolituskirjetele (PDF, PNG, JPG, DOCX, XLSX, TXT kuni 20 MB; faililaiendit ja
  faili päist kontrollitakse) ning **osalemise kinnitus PDF-ina**.

## Demo

- Kaks täiendavat demokontot infoturbejuhi ja andmekaitsespetsialisti lahusoleku näitamiseks
  (mõlemad ilma administraatoriõigusteta); vt demojuhendit süsteemi käsiraamatus.

## Tagasiside

Vigadest ja soovidest saab teada anda lehel
[Issues](https://github.com/coolstartnow/isms-builder/issues) või
[Discussions](https://github.com/coolstartnow/isms-builder/discussions).

---
© 2026 Claude Hecker
