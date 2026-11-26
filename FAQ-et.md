# KKK

*🇩🇪 [Deutsch](FAQ) · 🇬🇧 [English](FAQ-en) · 🇫🇷 [Français](FAQ-fr) · 🇳🇱 [Nederlands](FAQ-nl) · 🇭🇺 [Magyar](FAQ-hu) · 🇪🇪 Eesti*

### Kas ISMS Builder on majutatud teenus?

Ei. ISMS Builder on ainult ise majutatav — ei mingit pilve, ei mingeid SaaS-tasusid, ei mingit
hallatavat teenust. Kasutuselevõtt, TLS, turvaseadistus, varukoopiad, uuendused ja juurdepääsu haldus
on teie teha. Kogu kasutusotstarbe ja ulatuse leiate [avalehelt](Home-et).

### Kas ISMS Builder on GRC-tööriist?

Jah. Lisaks ISMS-i tuumale (poliitikad, SoA, riskid, varad, meetmed) katab see juhtimise
(juhtkonna ülevaatused, poliitikate kinnitused, auditiprogrammid), riskid (riskiregister, BIA,
tarnijad) ja vastavuse (mitu raamistikku ristviidetega, GDPR, NIS2 teavitustähtajad, auditi
tõendid). Versioon 1.85 (beeta) lisab NIST CSF 2.0, HIPAA Security Rule'i ja manipuleerimist
tuvastava auditilogi.

### Kas ISMS Builder toetab mitut klienti (multi-tenant)?

Praegu mitte. Üks paigaldus teenindab üht organisatsiooni; kontserni struktuuri (emaettevõte ja
tütarettevõtted) kajastavad *Üksused*. Mitu organisatsiooni — näiteks nõustaja kliendid —
töötavad eraldi eksemplarides, nt igaüks oma andmekataloogiga Dockeri konteineris.

### Kas saan töötada võrguühenduseta, nt reisil?

Jah, Androidi rakendusega: see töötab võrguühenduseta ja sünkroonib serveriga WiFi või failipaki
kaudu (mobiilne sünkroonimine, nõuab `STORAGE_BACKEND=json`). Rakendus pole veel avalikult
avaldatud.

### Kas ISMS Builder asendab sertifitseerimist või õigusnõu?

Ei. Tööriist aitab korraldada ja tõendada tööd ISO 27001, NIS2, GDPR-i ja BSI IT-Grundschutzi
suunas — tegelik hindamine jääb teile ja teie audiitorile.

### Mis on kõige kiirem viis alustada?

Lihtsaim on avaldatud Dockeri tõmmis, vt [Docker: tõmmise kasutamine ja
keskkonnamuutujad](Docker-et). Kohaliku Node.js-paigalduse jaoks ilma Dockerita:

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # set JWT_SECRET to a long random value: openssl rand -hex 32
npm start
```

Logige sisse andmetega `admin@example.com` / `adminpass` — vahetage parool kohe ära. Kui
`NODE_ENV=production` (Dockeri tõmmises alati nii), ei käivitu server alates versioonist 1.80.1
puuduva, lühikese või näidisväärtusega `JWT_SECRET` korral.

### Miks ISO 27001 meetmeid kaasas ei ole?

Sest ISO 27001, ISO 9000 ja ISO 9001 on autoriõigusega kaitstud standardid, mida ei tohi ilma
litsentsita levitada. BSI IT-Grundschutz, NIS2, EUCS, ELi tehisintellekti määrus ja CRA on selle
asemel täielikult eelinstallitud, sest need põhinevad avalikult kättesaadaval õigusaktidel.
Üksikasjad: [Arhitektuur ja moodulid](Architecture-and-Modules-et).

### Kuidas liikuda demoandmetelt päris tootmiskasutusele?

Ei liigugi: **demo ja tootmine ei segune kunagi.** Tootmine on alati **uus paigaldus** — seadistage
uus instants (soovitatav vaikeväärtus on `STORAGE_BACKEND=json`), looge oma administraator ja
määrake oma saladused. *Demo Reset* ja *Demo Import* on ainult demoinstantsi funktsioonid ega ole
varundus-, taastamis- ega migreerimisvahend; *Demo Import* töötab ainult väärtusega
`STORAGE_BACKEND=json`. Olemasoleva JSON-instantsi viimiseks SQLite'i, MariaDB-sse või PostgreSQL-i
kasutage käsku `node tools/migrate-json-to-knex.js` (sammud failis
[`docs/ISMS-build-documentation.md`](https://github.com/coolstartnow/isms-builder/blob/main/docs/ISMS-build-documentation.md)
jaotises „Umstellung“).

### Kuhu teatada vigadest või turvaprobleemidest?

Tavalistest vigadest ja funktsioonisoovidest andke teada [GitHubi Issue](https://github.com/coolstartnow/isms-builder/issues)
kaudu. **Palun ärge teatage turvaprobleemidest avalikult** — kasutage selle asemel [privaatset
haavatavusest teatamist](https://github.com/coolstartnow/isms-builder/security/advisories/new);
üksikasjad on failis [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md).

### Kes projekti hooldab ja kui kiiresti vastatakse?

Üks inimene, täiskohaga töö kõrvalt. Issue'dele ja aruteludele vastatakse tavaliselt paari päeva
jooksul; turvateated saavad prioriteedi. Kindlate tähtaegade või garanteeritud reageerimisaegade
jaoks on aus soovitus pöörduda kommertsmüüja poole.
