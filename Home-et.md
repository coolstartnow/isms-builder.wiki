# ISMS Builder — Wiki

*🇩🇪 [Deutsch](Home) · 🇬🇧 [English](Home-en) · 🇫🇷 [Français](Home-fr) · 🇳🇱 [Nederlands](Home-nl) · 🇭🇺 [Magyar](Home-hu) · 🇪🇪 Eesti*

**ISMS Builder** on **ise majutatav GRC-platvorm** (juhtimine, riskid ja vastavus), mille tuumaks
on infoturbe juhtimissüsteem (ISMS). See katab kogu vastavuse tsükli — poliitikatest, riskidest,
varadest, tarnijatest, auditeist ja intsidentidest kuni auditi tõenditeni — ISO 27001:2022, NIS2,
isikuandmete kaitse üldmääruse (GDPR), BSI IT-Grundschutzi, ISO 22301 ja muude raamistike, näiteks
NIST CSF 2.0 ja HIPAA Security Rule'i (versiooniga 1.85, beetas) jaoks, koos nendevaheliste
ristviidetega.

**Ei mingit pilve. Ei mingeid SaaS-tasusid. Teie andmed jäävad teie serverisse.**

> Mõeldud VKE-dele, IT-tiimidele ja nõustajatele, kes vajavad päris GRC/ISMS-tööriista ilma
> viiekohalise müüjalepinguta.

> **Turvaväljalase 1.84.1 – palun uuendage.** 1.84.1 **ei ole funktsionaalne väljalase**: see parandab turvavead
> ([turvateated](https://github.com/coolstartnow/isms-builder/security/advisories)) ja muud nõrkused (avaliku intsidenditeate piiramine, demoandmed mitte tootmises, aegunud
> tarnijalingid) ja toob ohutu uuendustee (`update.sh`). Uued funktsioonid tulevad järgmise funktsionaalse väljalaskega. **Uuendage
> ainult `update.sh`-ga või Dockeri kaudu (`docker compose pull && docker compose up -d`)** – ärge kunagi pakkige
> lähtekoodi ZIP-i rakenduse peale lahti ega kasutage `git pull` käsku, muidu kirjutavad demofailid teie andmed üle.
> Juhend: [Uuendamine (alates 1.84.1)](https://github.com/coolstartnow/isms-builder/blob/main/docs/module-update.et.md) ·
> [Väljalase 1.84.1](https://github.com/coolstartnow/isms-builder/releases/tag/v1.84.1)

> **Versiooniga 1.85 (beeta):** ühekordne sisselogimine ja LDAP, API-tõendid ja veebikonksud,
> NetBoxi sünkroonimine, valitav kohalik TI-liides, manipuleerimist tuvastav auditilogi ja uued
> meetmekataloogid — vt **[Eelvaade 1.85](Preview-1.85-Beta-et)**.

## Kasutusotstarve ja ulatus

Projekt sai alguse ühe ISMS-spetsialisti töövahendina ja kasvas sellest edasi. See on avatud
lähtekoodiga, sest töö võib olla kasulik ka teistele — mitte seetõttu, et see oleks maskeeritud
kommertstoode.

- **Kellele see on mõeldud**: väikesele ISMS-tiimile — sageli ühele inimesele, vahel käputäiele —,
  kes koostab ja peab juhtimissüsteemi dokumentatsiooni: poliitikad, riskid, varad, meetmed, tõendid.
- **Mida see teilt eeldab**: ise majutamine tähendab, et kasutuselevõtt, TLS, turvaseadistus,
  varukoopiad, uuendused, juurdepääsu haldus ja andmekaitsekohustused kõige kohta, mida salvestate,
  on teie teha. Projekt pakub mõistlikku vaikeseadistust, mitte hallatavat teenust.
- **Mis see ei ole**: ei ole majutatud SaaS-pakkumine, ei ole kommertstoeleping, ei ole SLA, ei ole
  sertifitseerimine mõne standardi suhtes ega ole õigusnõu.
- **Kes seda hooldab**: üks inimene, täiskohaga töö kõrvalt. Issue'sid ja arutelusid loetakse ning
  neile vastatakse, tavaliselt paari päeva jooksul.

## Selle wiki lehed

- **[Docker: tõmmise kasutamine ja keskkonnamuutujad](Docker-et)** — kuidas käivitada avaldatud
  GHCR-i tõmmist, JSON- ja PostgreSQL/MariaDB-seadistused, kõik olulised keskkonnamuutujad ning miks
  oma tõmmise ehitamine on tavaliselt tarbetu
- **[Arhitektuur ja moodulid](Architecture-and-Modules-et)** — koodi ülesehitus ja iga mooduli
  ülevaade
- **[KKK](FAQ-et)** — korduma kippuvad küsimused
- **[Kaastöö](Contributing-et)** — kuidas projektile kaasa aidata
- **[Eelvaade: uuendused versioonis 1.85 (beeta)](Preview-1.85-Beta-et)** — beetaarenduses
  olevad funktsioonid, pole veel avaldatud
- **[Uuendused versioonis 1.84](Preview-1.84-Beta-et)** — avaldatud 15. novembril 2026

## Seotud projektid

- **[NIS2 Quick-Check](https://github.com/coolstartnow/nis2-quickcheck)** — tasuta NIS2 enesekontroll (10 valdkonda × 5 küsimust,
  kõik 27 liikmesriiki, kõik 24 ELi ametlikku keelt), töötab täielikult brauseris.
- **[CRA-Check](https://coolstartnow.github.io/CRA-Check/?lang=et)** ([lähtekood](https://github.com/coolstartnow/CRA-Check)) —
  tasuta esmane hinnang **küberkerksuse määruse** (Cyber Resilience Act, määrus (EL) 2024/2847) kohta: kuni 11 küsimust
  kohaldamisala, erandite, rolli ja tooteklassi kohta koos vastavushindamismenetluse, rollipõhiste kohustuste ja tähtaegadega.
  Üks HTML-fail, töötab võrguühenduseta, jälgimiseta, kõigis 24 ELi ametlikus keeles. Ei ole õigusnõustamine.

Mõlemad on iseseisvad, ei ole ISMS Builderi osa ega ole selle kasutamiseks vajalikud.

## Olulised välislingid

- [README](https://github.com/coolstartnow/isms-builder#readme) — kiirstart, täielik
  funktsioonide loend, ekraanipildid
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — üksikasjalik
  moodulite dokumentatsioon (DE/EN/FR/NL/HU/ET), arhitektuuriviide, OpenAPI
  spetsifikatsioon
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Teekaart](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
