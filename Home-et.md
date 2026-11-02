# ISMS Builder — Wiki

*🇩🇪 [Deutsch](Home) · 🇬🇧 [English](Home-en) · 🇫🇷 [Français](Home-fr) · 🇳🇱 [Nederlands](Home-nl) · 🇭🇺 [Magyar](Home-hu) · 🇪🇪 Eesti*

**ISMS Builder** on **ise majutatav veebiplatvorm** infoturbe juhtimissüsteemi (ISMS) haldamiseks.
See katab kogu vastavuse tsükli — poliitikate koostamisest auditi tõenditeni — ISO 27001:2022,
NIS2, isikuandmete kaitse üldmääruse (GDPR), BSI IT-Grundschutzi ja muude raamistike jaoks.

**Ei mingit pilve. Ei mingeid SaaS-tasusid. Teie andmed jäävad teie serverisse.**

> Mõeldud VKE-dele, IT-tiimidele ja nõustajatele, kes vajavad päris ISMS-tööriista ilma
> viiekohalise müüjalepinguta.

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
- **[Eelvaade: uuendused versioonis 1.84 (beeta)](Preview-1.84-Beta-et)** — beetaarenduses olevad,
  veel avaldamata funktsioonid

## Olulised välislingid

- [README](https://github.com/coolstartnow/isms-builder#readme) — kiirstart, täielik
  funktsioonide loend, ekraanipildid
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — üksikasjalik
  moodulite dokumentatsioon (DE/EN/FR/NL/HU; eesti keel beetas), arhitektuuriviide, OpenAPI
  spetsifikatsioon
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Teekaart](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
