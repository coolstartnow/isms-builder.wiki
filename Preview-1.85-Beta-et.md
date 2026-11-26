# Eelvaade: uuendused versioonis 1.85 (beeta)

*🇩🇪 [Deutsch](Vorschau-1.85-Beta) · 🇬🇧 [English](Preview-1.85-Beta-en) · 🇫🇷 [Français](Preview-1.85-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.85-Beta-nl) · 🇭🇺 [Magyar](Preview-1.85-Beta-hu) · 🇪🇪 Eesti*

> **Seis: 26. november 2026 — arendusversioon `1.85.0-beta.13`. Pole veel avaldatud.**
> See leht kirjeldab beetaarenduses olevaid funktsioone. Need **ei ole saadaval avaldatud Dockeri
> tõmmises ega üheski väljalaskes** ja **väljalaskekuupäeva pole**. Maht, nimetused ja käitumine
> võivad enne väljalaset muutuda. Tootmiskasutuses kehtib avaldatud versioon (vt [Docker](Docker-et)).

Versiooniga 1.85 kasvab ISMS Builder ISMS-tööriistast **GRC-platvormiks** (juhtimine, riskid ja
vastavus): see ühendub ümbritsevate süsteemidega, peab manipuleerimist tuvastavat auditilogi ja
toob uusi meetmekatalooge koos raamistike vaheliste ristviidetega.

## Sisselogimine: ühekordne sisselogimine ja LDAP / Active Directory

- **OpenID Connect** (Microsoft Entra ID, Keycloak, Authentik, Okta, Dex jt): Authorization Code
  Flow koos PKCE, state'i ja nonce'iga. Kontod luuakse esimesel sisselogimisel; roll ja
  funktsioonid (CISO, andmekaitseametnik …) tulevad gruppidest ja uuendatakse igal sisselogimisel.
  Soovi korral väljalogimine ka identiteedipakkuja juures.
- **LDAP / Active Directory** tavalisel sisselogimislehel. TLS on kohustuslik (ldaps:// või
  StartTLS, sertifikaadi kontroll alati sees, oma CA võimalik). Paroole ei salvestata kunagi.
- Kohalikke kontosid ei võeta kunagi üle. „Peida kohalik sisselogimine” on võimalik ainult pärast
  allika edukat testi; hädaolukorraks on käsureatööriist.

## Automatiseerimine: API-tõendid ja veebikonksud

- **API-tõendid** n8n, Make'i, Node-REDi või oma skriptide jaoks: õigused mooduli kaupa,
  kohustuslik aegumiskuupäev (kuni üks aasta), valikuline IP-loend, tühistamine, päringupiirang.
  Haldus, kasutajad, seaded, eksport, SSO/LDAP ja 2FA ei ole tõendiga kunagi kättesaadavad.
- **Veebikonksud** intsidentide, meetmete, riskide, kinnitatud dokumentide, leidude, tarnijate
  enesehindamiste ja NetBoxi vigade kohta: andmetes pole isikuandmeid, HMAC-allkiri koos
  ajatempliga, kordused, kohaletoimetamise logi. Sihtkohad localhostis, link-local- ja
  pilvemetaandmete aadressidel on blokeeritud.
- Praktiline näide juhendis: uute andmekaitseintsidentide esmane hinnang n8n-i ja **kohapeal
  töötava** tehisintellektiga.

## Integratsioonid

- **NetBox** (ainult lugemine): seadmetest ja valikuliselt virtuaalmasinatest saavad varad.
  ISMS-i hinnanguid ei kirjutata kunagi üle; NetBoxist puuduvad objektid märgitakse, neid ei
  kustutata kunagi.
- **Valitav TI-liides:** Ollama või OpenAI-ühilduv server (llama.cpp, LM Studio, vLLM, LocalAI,
  Open WebUI …) koos ühenduse testiga.
- Kõik integratsioonid asuvad jaotises **Haldus → Integratsioonid** alamvahekaartidel, mille
  järjekorda saab määrata.

## Tõendikaitse (manipuleerimist tuvastav auditilogi)

- Teadlik, pöördumatu administraatori toiming. Seejärel läheb iga auditikirje
  **HMAC-SHA256-ahelasse** pitseeritud lõikudega; tõendite hävitamine (logi tühjendamine,
  demo lähtestamine, lõplik kustutamine) on keelatud.
- Kontroll liideses, igal käivitamisel ja ilma sisselogimiseta käsurealt. Leiud näidatakse koos
  asukohaga, tõendikoopia luuakse automaatselt.
- MariaDB või PostgreSQLi puhul saab rakenduselt ahela muutmise õiguse ära võtta; juhendi käske
  on laboris proovitud.
- Kaitse **tuvastab** muudatused, kuid ei takista neid. See ei ole sertifikaat ega õigusabi.

## Rohkem raamistikke, ristviidetega

Kõik kaasas olevad kataloogid on **vaikimisi välja lülitatud** ja lülitatakse sisse paigalduse
kaupa.

| Kataloog | Maht | Allikas / litsents |
|---|---|---|
| NIST CSF 2.0 | 106 alamkategooriat, rakendusnäited, NISTi teabeviited; **ristviited ISO/IEC 27001:2022 lisale A mõlemas suunas** | NIST CSWP 29, avaldatud NISTi loal |
| HIPAA Security Rule | 45 CFR §§ 164.308–164.316: 22 standardit, 43 rakendusnõuet (Required/Addressable) | USA föderaalõigus |
| Austraalia ISM / Essential Eight | 1066 meedet (profiil OFFICIAL) / 126 meedet (küpsustasemed 1–3) | ASD, CC BY 4.0 |
| EL NIS2 rakendusmäärus 2024/2690 | 53 nõuet ametlikes keeleversioonides de/en/fr/nl/hu/et | EUR-Lex |
| Ungari MK rendelet 7/2024 | 572 nõuete rühma turvaklasside kaupa | ametlik ungarikeelne tekst; ingliskeelsed lühipealkirjad on meie tõlge |

Iga kataloogi juures on allikas, versioon, litsents ja viide autorile. ISO tekste ei lisata endiselt
kunagi; oma litsentsitud väljaande impordite ise.

## Veel uut

- Teade sisselogimislehel uutest funktsioonidest, mille administraatorid peaksid seadistama.
- Varad prügikastis, filter päritolu järgi; skanneri import kannab nüüd nime „Greenbone/OpenVAS”.
- Uued juhendid kuues keeles: SSO ja LDAP, API-tõendid ja veebikonksud, tõendikaitse,
  SoA meetmed ja failivormingud, sisselogimise ja integratsioonide tõrkeotsing.

## Hea teada enne uuendamist (kui 1.85 ilmub)

- Andmebaasi muudatused tehakse automaatselt ja ainult lisavalt.
- Varundage ka SQLite'i, MariaDB või PostgreSQLi korral **andmekataloog**: API-tõendid,
  veebikonksud, logo, sünkroonimiskontod ja seansid on alati seal.
- Muutujaid `OLLAMA_HOST`, `OLLAMA_PORT` ja `OLLAMA_MODEL` enam ei loeta; seadistage TI jaotises
  Integratsioonid → TI või kasutage muutujat `OLLAMA_URL`.
- Uuendus ei lülita tõendikaitset sisse.

Kõik üksikasjad: [CHANGELOG](https://github.com/coolstartnow/isms-builder/blob/main/CHANGELOG.md)
(pärast väljalaset) ja moodulijuhendid kaustas [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

Eestikeelsed tekstid on meie enda tõlge; soovitatav on erialane ülevaatus.

---
© 2026 Claude Hecker
