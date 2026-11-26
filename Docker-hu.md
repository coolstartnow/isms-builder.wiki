# Docker: a képfájl használata és a környezeti változók

*🇩🇪 [Deutsch](Docker) · 🇬🇧 [English](Docker-en) · 🇫🇷 [Français](Docker-fr) · 🇳🇱 [Nederlands](Docker-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](Docker-et)*

## A közzétett képfájl

Minden kiadás GitHub-csomagként jelenik meg a GitHub Container Registryben, `linux/amd64` és
`linux/arm64` architektúrára — `:latest` és `:<version>` címkével (pl. `:1.80.1`):

```bash
docker compose up -d
# App runs at http://localhost:3000
```

Vagy Compose nélkül (a `data/` mappának bind mountnak kell lennie — az adatok soha nem kerülnek
bele a képfájlba):

```bash
docker run -d --name isms-builder -p 3000:3000 \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -v "$PWD/data:/app/data" \
  ghcr.io/coolstartnow/isms-builder:latest
```

Ez az alapértelmezés: az adatok egyszerű JSON-fájlokban tárolódnak a `./data` mappában — nincs
szükség adatbázis-konténerre. Kis csapatok számára ajánlott beállítás.

**Aláírt eredet ellenőrzése**: minden képfájl aláírt build-eredetigazolást hordoz, amely bizonyítja,
hogy valóban ebből a tárolóból épült, a GitHub Actions segítségével:

```bash
gh attestation verify oci://ghcr.io/coolstartnow/isms-builder:latest --owner coolstartnow
```

## PostgreSQL vagy MariaDB használata JSON helyett

A képfájl ezt eleve támogatja, de szükség van egy második konténerre (maga az adatbázis), valamint
néhány környezeti változóra, amelyek megmondják az alkalmazásnak, hogyan érje el azt. **Fontos, ha
csak a képfájlt töltötte le** (`docker pull ghcr.io/coolstartnow/isms-builder`) anélkül, hogy
klónozta volna ezt a tárolót: a `docker-compose.yml` és a `.env.example`, ahol ezek a változók
egyébként dokumentálva vannak, a Git-tárolóban találhatók, nem a képfájlban. Ez az oldal éppen ezért
létezik.

Az `isms-builder` képfájl soha nem tartalmaz adatbázis-kiszolgálót — a `postgres:17` (vagy a
`mariadb:11`) teljesen általános, üres adatbázismotor a Docker Hubról, amely semmit sem tud a projekt
tábláiról. Ezeket a táblákat (kockázatok, eszközök, SoA-intézkedések stb.) maga az alkalmazás hozza
létre automatikusan, amint elindul és üres adatbázist talál — nincs kézi SQL-import, nincs külön
migrációs lépés.

Két konténer, egy közös Docker-hálózat, majd megmondjuk az alkalmazásnak, hol találja az adatbázist:

```bash
# 1) An isolated network so the two containers can reach each other by name
docker network create isms-net

# 2) The database — empty until the app first connects and creates its tables
docker run -d --name isms-postgres --network isms-net \
  -e POSTGRES_DB=isms_builder \
  -e POSTGRES_USER=isms \
  -e POSTGRES_PASSWORD="$(openssl rand -hex 16)" \
  -v isms-postgres-data:/var/lib/postgresql/data \
  postgres:17-alpine

# 3) The app, pointed at that database by container name via Docker's built-in DNS —
#    no manual host/port juggling needed
docker run -d --name isms-builder --network isms-net -p 3000:3000 \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -e STORAGE_BACKEND=postgres \
  -e DB_HOST=isms-postgres \
  -e DB_PORT=5432 \
  -e DB_USER=isms \
  -e DB_PASS="<same password as POSTGRES_PASSWORD above>" \
  -e DB_NAME=isms_builder \
  ghcr.io/coolstartnow/isms-builder:latest
```

MariaDB esetén: cserélje a `postgres:17-alpine` képfájlt `mariadb:11`-re, a 2. lépésben használja a
`MARIADB_DATABASE` / `MARIADB_USER` / `MARIADB_PASSWORD` változókat, a 3. lépésben pedig a
`STORAGE_BACKEND=mariadb` / `DB_PORT=3306` értékeket.

**A Compose-felhasználók ezt készen kapják**: a `docker-compose.yml` már tartalmazza a `mariadb` és
a `postgres` szolgáltatásprofilokat (alapból megjegyzésbe téve, a változók magyarázatával) — a
`docker compose --profile postgres up -d` a két konténert automatikusan összekötve indítja el,
kézi hálózatkezelés és jelszómásolás nélkül.

## A környezeti változók áttekintése

| Változó | Cél |
|---|---|
| `JWT_SECRET` | *(kötelező)* A JWT-aláíráshoz használt titok — legalább 32 véletlen karakter (`openssl rand -hex 32`). A konténerben (`NODE_ENV=production`) a szerver az 1.80.1 óta nem indul el hiányzó, rövid vagy helyőrző titokkal (pl. a `.env.docker` fájlból származó `CHANGE_ME_…`) |
| `PORT` | HTTP/HTTPS figyelőport, alapértelmezés: `3000` |
| `STORAGE_BACKEND` | `json` (alapértelmezett), `sqlite`, `postgres`/`pg` vagy `mariadb` |
| `DB_HOST` | Az adatbázis-konténer hosztneve — közös hálózaton egyszerűen a `--name` |
| `DB_PORT` | `5432` PostgreSQL esetén, `3306` MariaDB esetén |
| `DB_USER` / `DB_PASS` / `DB_NAME` | Egyezniük kell az adatbázis-konténeren beállított értékekkel |
| `SSL_CERT_FILE` / `SSL_KEY_FILE` | A TLS-tanúsítvány/-kulcs útvonala → bekapcsolja a HTTPS-t |
| `DATA_DIR` | Felülírja az adatkönyvtárat (Docker-kötetekhez), alapértelmezés: `./data` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | SMTP az e-mail-értesítésekhez |

A projekt által ismert **összes** környezeti változó teljes, kereszthivatkozásos listája (beleértve
az SSL-t, a fordított proxy megbízhatóságát, az SMTP-t, a 2FA-t és még sok mást) a tárolóban lévő
[`.env.example`](https://github.com/coolstartnow/isms-builder/blob/main/.env.example) fájlban
található.

### Újdonság az 1.85-ben (béta)

Új, opcionális változók: `AI_PROVIDER`, `NETBOX_TOKEN`, `AUDIT_HMAC_KEY` / `AUDIT_HMAC_KEY_FILE`
(a bizonyítékvédelem kulcsa az adatkönyvtáron kívül), `AUDIT_LOG_MAX`,
`API_TOKEN_RATE_PER_MIN`. **Tartsa meg az adatkötetet** PostgreSQL vagy MariaDB esetén is: az API-tokenek,
a webhookok, az embléma, a szinkronfiókok és a munkamenetek mindig a `DATA_DIR` könyvtárban vannak.

## Hogyan jön létre az adatbázisséma?

Sem a `postgres:17`, sem a `mariadb:11` nem tud semmit erről a projektről — általános, üres
adatbázismotorok. Nincs importálandó SQL-mentés és nincs külön migrációs parancs. Ehelyett maga az
alkalmazáskód
([`server/db/knexDatabase.js`](https://github.com/coolstartnow/isms-builder/blob/main/server/db/knexDatabase.js))
hozza létre az összes szükséges táblát, amint a konténer elindul és üres adatbázist talál — a
`hasTable()`/`createTable()` hívásokkal, mielőtt az alkalmazás HTTP-kéréseket fogadna. Ettől
idempotens: az első indítás felépíti a teljes sémát, minden további újraindítás ugyanazon az
adatbázison észrevétlenül semmit sem csinál. Élesben ellenőrizve SQLite-tal, MariaDB 11-gyel és
PostgreSQL 17-tel (lásd: [#70](https://github.com/coolstartnow/isms-builder/issues/70)).

## Építés forrásból (opcionális)

Vegye ki a megjegyzésből a `build:` blokkot a `docker-compose.yml` fájlban, és futtassa:
`docker compose up -d --build`.

## Miért nem építi meg egyszerűen az ember maga?

Jogos kérdés: ha a képfájl saját építése csak körülbelül 2 percig tart — miért kell kész GHCR-képfájlt
közzétenni? A válasz: az építési idő ritkán az igazi akadály, több okból is — néhány különösen
fontos egy ISMS- és megfelelőségi eszköz esetében:

1. **Az építés előtti beállítási idő.** Aki csak értékeli az eszközt, annak gyakran nincs kész,
   működő Docker-építőkörnyezete — ez több időbe kerül, mint maga az építés.
2. **Bizalom az építési folyamatban.** A `Dockerfile` alapképfájlokat és csomagokat tölt le a
   hálózatról. Saját építésnél minden ilyen felsőbb forrásban meg kell bíznia — az egyetlen gondozott,
   aláírt képfájl helyett (lásd az eredetellenőrzést fent).
3. **Reprodukálhatóság.** Egy saját építésű képfájl kiszámíthatatlanul eltérhet a hivatalostól a
   hálózati időtúllépések, a mozgó `latest` címkék vagy a vállalati proxyk miatt. A GHCR-képfájl
   ismert, rögzített állapot.
4. **A Docker szokásos elvárása.** Dockernél a „letöltés és futtatás” a megszokott eset, nem a
   „klónozás és építés”.
5. **Megfelelőségi és auditkörnyezet (itt különösen lényeges)**: sok szervezetben a fejlesztők nem
   építhetnek akármilyen Dockerfile-t, és nem tölthetnek le alapképfájlokat a hálózatról — egy
   jóváhagyott, aláírt képfájl egy registryből gyakran az egyetlen gyakorlatias és ellenőrizhető út.
   Egy éppen ilyen környezetekben futó ISMS-eszköznél az aláírt GHCR-képfájl nemcsak kényelmesebb —
   megfelel annak is, hogy maga a projekt hangsúlyt fektet a nyomon követhető eredetre.
