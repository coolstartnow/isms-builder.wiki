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
