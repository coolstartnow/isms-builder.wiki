# ISMS Builder — Wiki

*🇩🇪 [Deutsch](Home) · 🇬🇧 [English](Home-en) · 🇫🇷 [Français](Home-fr) · 🇳🇱 [Nederlands](Home-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](Home-et)*

Az **ISMS Builder** egy **saját üzemeltetésű GRC-platform** (irányítás, kockázat és megfelelés),
amelynek magja egy információbiztonság-irányítási rendszer (ISMS). Lefedi a teljes megfelelőségi
ciklust — a szabályzatoktól, kockázatoktól, eszközöktől, beszállítóktól, auditoktól és incidensektől
az auditbizonyítékokig — az ISO 27001:2022, a NIS2, a GDPR, a BSI IT-Grundschutz, az ISO 22301 és
más keretrendszerek, például a NIST CSF 2.0 és a HIPAA Security Rule (az 1.85-tel, béta) esetében,
a köztük lévő kereszthivatkozásokkal.

**Nincs felhő. Nincs SaaS-díj. Az adatai az Ön szerverén maradnak.**

> Kis- és középvállalkozásoknak, informatikai csapatoknak és tanácsadóknak készült, akiknek valódi
> GRC/ISMS-eszközre van szükségük ötjegyű szállítói szerződés nélkül.

> **1.84.1 biztonsági kiadás – kérjük, frissítsen.** Az 1.84.1 **nem funkcionális kiadás**: biztonsági hibákat javít
> ([biztonsági közlemények](https://github.com/coolstartnow/isms-builder/security/advisories)) és további gyengeségeket (a nyilvános incidensbejelentés korlátozása, nincs demóadat éles
> üzemben, lejárt beszállítói hivatkozások),
> és biztonságos frissítési utat hoz (`update.sh`). Az új funkciók a következő funkcionális kiadással érkeznek.
> **Csak az `update.sh`-val vagy Dockerrel frissítsen (`docker compose pull && docker compose up -d`)** – soha ne
> csomagoljon ki forráskód-ZIP-et az alkalmazás fölé, és ne használja a `git pull` parancsot, különben demófájlok írják
> felül az adatait. Útmutató: [Frissítés (1.84.1-től)](https://github.com/coolstartnow/isms-builder/blob/main/docs/module-update.hu.md) ·
> [1.84.1 kiadás](https://github.com/coolstartnow/isms-builder/releases/tag/v1.84.1)

> **Az 1.85-tel (béta):** egyszeri bejelentkezés és LDAP, API-tokenek és webhookok, NetBox-szinkron,
> választható helyi MI-felület, manipulációt felismerő auditnapló és új kontrollkatalógusok —
> lásd: **[Előzetes 1.85](Preview-1.85-Beta-hu)**.

## Rendeltetés és hatókör

A projekt egyetlen ISMS-szakember munkaeszközeként indult, és onnan nőtt tovább. Azért nyílt
forráskódú, mert a munka mások számára is hasznos lehet — nem azért, mert álcázott kereskedelmi
termék volna.

- **Kinek készült**: kis ISMS-csapatnak — gyakran egyetlen személynek, néha néhány főnek —, amely
  egy irányítási rendszer dokumentációját készíti és vezeti: szabályzatok, kockázatok, eszközök,
  intézkedések, bizonyítékok.
- **Mit vár Öntől**: a saját üzemeltetés azt jelenti, hogy a telepítés, a TLS, a rendszerkeményítés,
  a mentések, a frissítések, a hozzáférés-kezelés, valamint az Ön által tárolt adatokra vonatkozó
  adatvédelmi kötelezettségek az Ön feladatai. A projekt észszerű alapbeállítást ad, nem felügyelt
  szolgáltatást.
- **Mi nem**: nem üzemeltetett SaaS-ajánlat, nem kereskedelmi támogatási szerződés, nincs SLA,
  nem tanúsítás semmilyen szabvány szerint, és nem jogi tanács.
- **Ki tartja karban**: egyetlen személy, teljes munkaidős állás mellett. Az issue-kat és a
  beszélgetéseket elolvassa és megválaszolja, általában néhány napon belül.

## A wiki oldalai

- **[Docker: a képfájl használata és a környezeti változók](Docker-hu)** — hogyan futtassa a közzétett
  GHCR-képfájlt, JSON vagy PostgreSQL/MariaDB alapú beállítások, az összes lényeges környezeti
  változó, és miért felesleges általában saját képfájlt építeni
- **[Architektúra és modulok](Architecture-and-Modules-hu)** — a kód felépítése és az egyes
  modulok áttekintése
- **[GYIK](FAQ-hu)** — gyakran ismételt kérdések
- **[Közreműködés](Contributing-hu)** — hogyan járulhat hozzá a projekthez
- **[Előzetes: újdonságok az 1.85-ös verzióban (béta)](Preview-1.85-Beta-hu)** — béta
  fejlesztés alatt álló funkciók, még nincsenek kiadva
- **[Újdonságok az 1.84-es verzióban](Preview-1.84-Beta-hu)** — megjelent 2026. november 15-én

## Kapcsolódó projektek

- **[NIS2 Quick-Check](https://github.com/coolstartnow/nis2-quickcheck)** — ingyenes NIS2-önellenőrzés (10 terület × 5 kérdés,
  mind a 27 tagállam, mind a 24 hivatalos uniós nyelv), teljesen a böngészőben fut.
- **[CRA-Check](https://coolstartnow.github.io/CRA-Check/?lang=hu)** ([forráskód](https://github.com/coolstartnow/CRA-Check)) —
  ingyenes előzetes értékelés a **kiberrezilienciáról szóló jogszabályhoz** (Cyber Resilience Act, (EU) 2024/2847 rendelet):
  legfeljebb 11 kérdés a hatályról, a kivételekről, a szerepkörről és a termékosztályról, megfelelőségértékelési eljárással,
  szerepkörönkénti kötelezettségekkel és határidőkkel. Egyetlen HTML-fájl, offline is használható, nyomkövetés nélkül, mind a
  24 hivatalos uniós nyelven. Nem jogi tanácsadás.

Mindkettő önálló, nem része az ISMS Buildernek, és a használatához nem szükséges.

## Fontos külső hivatkozások

- [README](https://github.com/coolstartnow/isms-builder#readme) — gyorsindítás, teljes
  funkciólista, képernyőképek
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — részletes
  modul-dokumentáció (DE/EN/FR/NL/HU/ET), architektúra-referencia, OpenAPI-leírás
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Útiterv](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
