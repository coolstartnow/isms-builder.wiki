# GYIK

*🇩🇪 [Deutsch](FAQ) · 🇬🇧 [English](FAQ-en) · 🇫🇷 [Français](FAQ-fr) · 🇳🇱 [Nederlands](FAQ-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](FAQ-et)*

### Az ISMS Builder üzemeltetett szolgáltatás?

Nem. Az ISMS Builder kizárólag saját üzemeltetésű — nincs felhő, nincs SaaS-díj, nincs felügyelt
szolgáltatás. A telepítés, a TLS, a rendszerkeményítés, a mentések, a frissítések és a
hozzáférés-kezelés az Ön feladata. A teljes rendeltetést és hatókört lásd a [Kezdőlapon](Home-hu).

### GRC-eszköz az ISMS Builder?

Igen. Az ISMS-magon (szabályzatok, SoA, kockázatok, eszközök, intézkedések) túl lefedi az
irányítást (vezetőségi átvizsgálások, szabályzat-tudomásulvételek, auditprogramok), a kockázatot
(kockázatnyilvántartás, BIA, beszállítók) és a megfelelést (több keretrendszer
kereszthivatkozásokkal, GDPR, NIS2 bejelentési határidők, auditbizonyítékok). Az 1.85 (béta) a
NIST CSF 2.0-t, a HIPAA Security Rule-t és egy manipulációt felismerő auditnaplót hoz.

### Több bérlős (multi-tenant) az ISMS Builder?

Jelenleg nem. Egy telepítés egy szervezetet szolgál ki; a vállalatcsoport szerkezetét (holding és
leányvállalatok) a *Szervezeti egységek* képezik le. Több szervezet — például egy tanácsadó ügyfelei —
külön példányokban fut, pl. mindegyik saját adatkönyvtárral rendelkező Docker-konténerben.

### Dolgozhatok offline, például utazás közben?

Igen, az Android-alkalmazással: offline működik, és Wi-Fi-n vagy fájlcsomagon keresztül
szinkronizál a szerverrel (mobil szinkron, `STORAGE_BACKEND=json` szükséges). Az alkalmazás még
nincs nyilvánosan kiadva.

### Az ISMS Builder helyettesíti a tanúsítást vagy a jogi tanácsadást?

Nem. Az eszköz az ISO 27001, a NIS2, a GDPR és a BSI IT-Grundschutz felé vezető munka
megszervezésében és igazolásában segít — a tényleges értékelés az Ön és az auditora feladata marad.

### Mi a leggyorsabb módja a kezdésnek?

A legegyszerűbb a közzétett Docker-képfájl, lásd: [Docker: a képfájl használata és a környezeti
változók](Docker-hu). Helyi Node.js-telepítéshez Docker nélkül:

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # set JWT_SECRET to a long random value: openssl rand -hex 32
npm start
```

Jelentkezzen be az `admin@example.com` / `adminpass` adatokkal — a jelszót azonnal módosítsa.
`NODE_ENV=production` esetén (a Docker-képfájlban mindig ez a helyzet) a szerver az 1.80.1 óta nem
indul el hiányzó, rövid vagy helyőrző `JWT_SECRET` mellett.

### Miért nem tartalmazza a program az ISO 27001 intézkedéseit?

Mert az ISO 27001, az ISO 9000 és az ISO 9001 szerzői jogvédelem alatt álló szabványok, amelyeket
licenc nélkül nem lehet terjeszteni. A BSI IT-Grundschutz, a NIS2, az EUCS, az EU MI-rendelete és a
CRA ehelyett teljesen előre telepítve érhető el, mert nyilvánosan hozzáférhető jogszabályokon
alapulnak. Részletek: [Architektúra és modulok](Architecture-and-Modules-hu).

### Hogyan lépek át a demóadatokról az éles használatra?

Sehogy: **a demó és az éles üzem soha nem keveredik.** Az éles üzem mindig **új telepítés** —
állítson fel új példányt (a `STORAGE_BACKEND=json` az ajánlott alapbeállítás), hozza létre saját
rendszergazdáját, és adja meg saját titkait. A *Demo Reset* és a *Demo Import* kizárólag a demó
példány funkciói, és nem mentési, helyreállítási vagy migrációs eszközök; a *Demo Import* csak
`STORAGE_BACKEND=json` mellett működik. Meglévő JSON-példány SQLite-ra, MariaDB-re vagy
PostgreSQL-re költöztetéséhez használja a `node tools/migrate-json-to-knex.js` parancsot (a lépések
a [`docs/ISMS-build-documentation.md`](https://github.com/coolstartnow/isms-builder/blob/main/docs/ISMS-build-documentation.md)
„Umstellung” szakaszában).

### Hol jelenthetek hibát vagy biztonsági problémát?

A szokásos hibákat és funkciókéréseket [GitHub Issue](https://github.com/coolstartnow/isms-builder/issues)
formájában. **A biztonsági problémákat ne nyilvánosan jelentse** — használja inkább a [privát
sérülékenységbejelentést](https://github.com/coolstartnow/isms-builder/security/advisories/new);
a részletek a [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
fájlban találhatók.

### Ki tartja karban a projektet, és milyen gyors a válasz?

Egyetlen személy, teljes munkaidős állás mellett. Az issue-kra és a beszélgetésekre általában
néhány napon belül érkezik válasz; a biztonsági bejelentések elsőbbséget kapnak. Rögzített
határidőkhöz vagy garantált válaszidőkhöz a kereskedelmi szállító az őszinte ajánlás.
