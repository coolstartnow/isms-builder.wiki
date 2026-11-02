# Előzetes: újdonságok az 1.84-es verzióban (béta)

*🇩🇪 [Deutsch](Vorschau-1.84-Beta) · 🇬🇧 [English](Preview-1.84-Beta-en) · 🇫🇷 [Français](Preview-1.84-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.84-Beta-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](Preview-1.84-Beta-et)*

> **Állapot: 2026. november 2. — fejlesztői verzió: `1.84.0-beta.35`. Még nincs kiadva.**
> Ez az oldal béta fejlesztés alatt álló funkciókat ír le. **Sem a közzétett Docker-képfájlban, sem
> egyetlen kiadásban nem érhetők el**, és **nincs megjelenési dátum**. A terjedelem, az elnevezések
> és a működés a kiadásig változhatnak. Éles használatra továbbra is a közzétett verzió érvényes
> (lásd: [Docker](Docker-en)).

Minden szöveg és sablon testre szabandó javaslat — **nem jogi tanács**, és nem hivatalos
ellenőrzőlista. A francia, holland, magyar és észt szakszövegek saját fordításaink; szakmai
ellenőrzés javasolt.

## Új nyelv: észt (Eesti)

A német, angol, francia, holland és magyar mellett **észt** nyelven is elérhető az alkalmazás,
hatodik nyelvként. A bétában teljesen megvalósult:

- **Felület és szerverüzenetek:** a felület összes szövege (mintegy 2700) és a szerver üzenet- és
  címketáblái.
- **Tartalmak:** GDPR-sablonok, DPIA-sablonok előzetes vizsgálattal, üzletmenet-folytonossági
  sablonok (BIA, tervek és gyakorlatok), a mesterséges intelligenciás vázlatok katalógusának mind a
  149 címe, valamint az SoA/NIS2-katalógus.
- **Dokumentáció:** a modulok felhasználói útmutatói észt nyelven is elérhetők
  (`docs/*.et.md`).
- **Demó:** saját észt demókészlet országspecifikus forgatókönyvekkel, nem puszta fordítás. Ugyanez
  igaz a magyar demókészletre is.
- **Nyelvválasztás:** az észt nyelv megjelenik a bejelentkezési oldalon és a nyelvválasztókban; az
  `et` böngészőnyelv automatikusan ezt választja. A franciához, hollandhoz és magyarhoz hasonlóan:
  **saját fordítás, anyanyelvi beszélők nem ellenőrizték.**
- **MI-vázlatok:** a kérés nyelve a felület nyelve vagy az angol.

## Szállítói önértékelés

- **Kérdőívsablonok** (Szállítók → Kérdőívsablonok): két katalógus — „Standard” (19 kérdés) és
  „NIS2 szállítói felülvizsgálat” (56 kérdés 13 szakaszban, az (EU) 2022/2555 irányelv 20. cikke,
  21. cikk (2) bekezdés a)–j) pontja és 23. cikke szerint felépítve; saját megfogalmazás, nem
  hivatalos ellenőrzőlista). A kérdések sablononként és szállítónként módosíthatók, kötelezőként
  jelölhetők, és megjegyzéssel láthatók el. A NIS2-katalógus németül és angolul érhető el; a többi
  nyelven egyelőre angol szöveg jelenik meg.
- **Nyelv, kapcsolattartó, cím:** a hivatkozás létrehozásakor csak a szervezeti beállításokban
  engedélyezett nyelvek közül lehet választani. Minden kérdőívnek van kapcsolattartója
  (alapértelmezés szerint a CISO); a szervezet címét a szervezeti beállításokban kell megadni.
- **Kitölthető PDF-űrlap:** a kérdőív kitölthető PDF-ként letölthető (logó, cím, kapcsolattartó,
  igen/nem mezők, szövegmezők). A hozzáférési token nincs benne a PDF-ben.
- **Válaszok kézi rögzítése:** más úton érkező válaszok (pl. kitöltött űrlap) kézzel rögzíthetők.
- **Különálló „postaláda” (opcionális):** ehhez a belső ISMS Buildert nem kell az internetre
  kitenni. Egy külön kis szolgáltatás fogadja a szállítók válaszait, és **nem tartalmaz ISMS-adatot**.
  A builder a kérdőíveket *kifelé irányuló* kapcsolattal helyezi el ott, és a válaszokat is
  *kifelé irányuló* kapcsolattal kéri le. A szállító böngészője **elküldés előtt titkosítja a
  válaszokat** (AES-256-GCM; a kulcsot RSA-OAEP-256 csomagolja a builder nyilvános kulcsához). A
  privát kulcs a builderben marad; a postaláda csak titkosított szöveget lát. A szolgáltatás
  önálló projekt, és **még nincs közzétéve**.

## PDF és nyomtatás

- **Választható betűtípus** (Adminisztráció → Szervezet): Liberation Sans (alapértelmezett), Noto
  Sans, DejaVu Sans, **saját betűtípus** (feltöltés) vagy a szabványos PDF-betűtípus, a Helvetica.
  A mellékelt betűtípusok az EU mind a 24 hivatalos nyelvének betűit tartalmazzák (saját
  betűlistákkal ellenőrizve), így pl. a magyar ő/ű, a lengyel ł, valamint a bolgár és görög szöveg
  helyesen jelenik meg.
- Érvényes a szerver által létrehozott összes PDF-re (dokumentumexport, részvételi igazolás,
  szállítói űrlap) **és** a modulok nyomtatási nézeteire.
- A **kód és a hivatkozások** (írógép-stílus) *Nimbus Mono PS* betűtípussal jelennek meg.
  Helvetica esetén a Courier marad. Saját betűtípus feltöltésekor a szerver ellenőrzi, hogy az
  engedélyezi-e a PDF-be ágyazást.

## Üzletmenet-folytonosság (BCM)

- **ISO 22301 követelményregiszter:** a 4–10. fejezet fastruktúrában, állapottal, felelősökkel,
  bizonyítékkal és a BIA-khoz, tervekhez és gyakorlatokhoz fűződő kapcsolatokkal, valamint
  lefedettségi sávval. **A szabvány szövegét nem szállítjuk** — a rendszergazda importálja a
  licencelt kiadásból.
- **Sablonok** BIA-hoz (8), tervekhez (9, pl. kibertámadás/zsarolóvírus, informatikai
  vészhelyzet, áramkimaradás, telephely kiesése, szállító kiesése, járvány, válságkommunikáció) és
  gyakorlatokhoz (6).
- **MI-vázlatok** tervekhez és gyakorlatokhoz a védett párbeszédablakon keresztül (lásd lent).
- Új bevezető az ISO 22301-hez a modul útmutatójában (saját szavainkkal, szabványszöveg nélkül).

## Adatvédelem (GDPR)

- **DPIA:** kilenc sablon jellemző adatkezelésekhez (pl. videómegfigyelés, profilalkotás,
  egészségügyi adatok, biometrikus beléptetés, bejelentési rendszer, toborzás), „szükséges-e DPIA?”
  előzetes vizsgálat, jóváhagyás előtti felülvizsgálati lépés az adatvédelmi tisztviselő
  véleményével, valamint nyomtatási nézet.
- **Sablonok** az adatkezelési nyilvántartáshoz (14), adatfeldolgozói megállapodásokhoz (12),
  adatvédelmi incidensekhez (10), érintetti jogokhoz (10) és TOM-okhoz (24) hat nyelven (DE, EN,
  FR, NL, HU, ET). A sablon csak előtölti az űrlapot; mentésig semmi sem jön létre.

## Dokumentumok és MI-vázlatok

- Az összes dokumentum **CSV-exportja** és **CSV-importja** előnézettel. Az import csak új
  tervezeteket hoz létre, és soha nem módosít meglévő dokumentumot.
- **Helyőrzők kitöltése** a beillesztett szövegben is (`{{COMPANY_NAME}}`, `{{ISMS_OWNER}}`, … az
  Adminisztráció → Szervezet beállításaiból).
- **MI-vázlatok (szabályzat-asszisztens):** két út ugyanabban a párbeszédablakban — a
  csatlakoztatott helyi MI-n (Ollama) keresztül, vagy a „Szöveg másolása” gombbal egy tetszőleges
  MI-be. Egy szűrő blokkolja a személyes adatokat; a címlista 149 tételt tartalmaz.

## Képzés

- **Mellékletek** a képzési rekordokhoz (PDF, PNG, JPG, DOCX, XLSX, TXT, legfeljebb 20 MB; a
  kiterjesztést és a fájlfejlécet ellenőrizzük), valamint **részvételi igazolás PDF-ben**.

## Demó

- Két további demófiók a CISO és az adatvédelmi tisztviselő szétválasztásához (mindkettő
  rendszergazdai jogok nélkül); lásd a demóútmutatót a rendszerkézikönyvben.

## Visszajelzés

Hibákat és kívánságokat szívesen fogadunk az
[Issues](https://github.com/coolstartnow/isms-builder/issues) vagy a
[Discussions](https://github.com/coolstartnow/isms-builder/discussions) oldalon.

---
© 2026 Claude Hecker
