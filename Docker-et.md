# Docker: tõmmise kasutamine ja keskkonnamuutujad

*🇩🇪 [Deutsch](Docker) · 🇬🇧 [English](Docker-en) · 🇫🇷 [Français](Docker-fr) · 🇳🇱 [Nederlands](Docker-nl) · 🇭🇺 [Magyar](Docker-hu) · 🇪🇪 Eesti*

## Avaldatud tõmmis

Iga väljalase avaldatakse GitHubi paketina GitHub Container Registry's, arhitektuuridele
`linux/amd64` ja `linux/arm64` — siltidega `:latest` ja `:<version>` (nt `:1.80.1`):

```bash
docker compose up -d
# App runs at http://localhost:3000
```

Või ilma Compose'ita (`data/` peab olema bind mount — andmeid ei pakita kunagi tõmmisesse):

```bash
docker run -d --name isms-builder -p 3000:3000 \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -v "$PWD/data:/app/data" \
  ghcr.io/coolstartnow/isms-builder:latest
```

See on vaikeseadistus: andmed salvestatakse tavaliste JSON-failidena kausta `./data` — andmebaasi
konteinerit pole vaja. Soovitatav seadistus väikestele tiimidele.

**Allkirjastatud päritolu kontroll**: iga tõmmis kannab allkirjastatud ehituse päritoluttõendit,
mis tõestab, et see ehitati tõepoolest sellest hoidlast GitHub Actionsi kaudu:

```bash
gh attestation verify oci://ghcr.io/coolstartnow/isms-builder:latest --owner coolstartnow
```

## PostgreSQL-i või MariaDB kasutamine JSON-i asemel

Tõmmis toetab seda kohe, kuid vaja on teist konteinerit (andmebaas ise) ning käputäit
keskkonnamuutujaid, mis ütlevad rakendusele, kuidas seda kätte saada. **Oluline, kui tõmbasite
ainult tõmmise** (`docker pull ghcr.io/coolstartnow/isms-builder`) ega kloonind seda hoidlat:
`docker-compose.yml` ja `.env.example`, kus need muutujad on muidu dokumenteeritud, asuvad Giti
hoidlas, mitte tõmmises endas. Just seetõttu see leht olemas ongi.

Tõmmis `isms-builder` ei sisalda kunagi ise andmebaasiserverit — `postgres:17` (või `mariadb:11`)
on täiesti üldine, tühi andmebaasimootor Docker Hubist, mis ei tea selle projekti tabelitest midagi.
Need tabelid (riskid, varad, SoA meetmed jne) loob rakendus ise automaatselt, niipea kui see
käivitub ja leiab tühja andmebaasi — käsitsi SQL-i importi ega eraldi migreerimissammu pole.

Kaks konteinerit, üks ühine Dockeri võrk, ja seejärel öeldakse rakendusele, kust andmebaas leida:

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

MariaDB jaoks: asendage `postgres:17-alpine` tõmmisega `mariadb:11`, kasutage 2. sammus muutujaid
`MARIADB_DATABASE` / `MARIADB_USER` / `MARIADB_PASSWORD` ning 3. sammus
`STORAGE_BACKEND=mariadb` / `DB_PORT=3306`.

**Compose'i kasutajad saavad selle valmiskujul**: `docker-compose.yml` sisaldab juba teenuseprofiile
`mariadb` ja `postgres` (vaikimisi kommenteeritud, koos muutujate selgitustega) —
`docker compose --profile postgres up -d` käivitab mõlemad konteinerid automaatselt omavahel
ühendatuna, ilma käsitsi võrgu seadistamise ja parooli kopeerimiseta.

## Keskkonnamuutujate ülevaade

| Muutuja | Otstarve |
|---|---|
| `JWT_SECRET` | *(kohustuslik)* JWT allkirjastamise saladus — vähemalt 32 juhuslikku märki (`openssl rand -hex 32`). Konteineris (`NODE_ENV=production`) ei käivitu server alates versioonist 1.80.1 puuduva, lühikese või näidissaladusega (nt `CHANGE_ME_…` failist `.env.docker`) |
| `PORT` | HTTP/HTTPS kuulamisport, vaikimisi `3000` |
| `STORAGE_BACKEND` | `json` (vaikimisi), `sqlite`, `postgres`/`pg` või `mariadb` |
| `DB_HOST` | Andmebaasikonteineri hostinimi — ühisel võrgul lihtsalt selle `--name` |
| `DB_PORT` | `5432` PostgreSQL-i, `3306` MariaDB jaoks |
| `DB_USER` / `DB_PASS` / `DB_NAME` | Peavad ühtima sellega, mille andmebaasikonteineril määrasite |
| `SSL_CERT_FILE` / `SSL_KEY_FILE` | TLS-sertifikaadi/-võtme teed → lülitab sisse HTTPS-i |
| `DATA_DIR` | Asendab andmekataloogi (Dockeri köidete jaoks), vaikimisi `./data` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | SMTP e-posti teavituste jaoks |

Täielik, ristviidetega loend **kõigist** keskkonnamuutujatest, mida see projekt tunneb (sh SSL,
pöördvahendaja usaldus, SMTP, 2FA jm), asub hoidlas failis
[`.env.example`](https://github.com/coolstartnow/isms-builder/blob/main/.env.example).

### Uus versioonis 1.85 (beeta)

Uued valikulised muutujad: `AI_PROVIDER`, `NETBOX_TOKEN`, `AUDIT_HMAC_KEY` / `AUDIT_HMAC_KEY_FILE`
(tõendikaitse võti väljaspool andmekataloogi), `AUDIT_LOG_MAX`,
`API_TOKEN_RATE_PER_MIN`. **Säilitage andmeköide** ka PostgreSQLi või MariaDB korral: API-tõendid,
veebikonksud, logo, sünkroonimiskontod ja seansid on alati kaustas `DATA_DIR`.

## Kuidas andmebaasi skeem luuakse?

Ei `postgres:17` ega `mariadb:11` tea sellest projektist midagi — need on üldised, tühjad
andmebaasimootorid. SQL-i tõmmist importida ega eraldi migreerimiskäsku pole. Selle asemel loob
rakenduse kood ise
([`server/db/knexDatabase.js`](https://github.com/coolstartnow/isms-builder/blob/main/server/db/knexDatabase.js))
kõik vajalikud tabelid, niipea kui konteiner käivitub ja leiab tühja andmebaasi — käskudega
`hasTable()`/`createTable()`, enne kui rakendus HTTP-päringuid vastu võtma hakkab. See teeb protsessi
idempotentseks: esimene käivitus ehitab kogu skeemi, iga hilisem taaskäivitus samal andmebaasil ei
tee märkamatult midagi. Päriselt kontrollitud SQLite'i, MariaDB 11 ja PostgreSQL 17 vastu (vt
[#70](https://github.com/coolstartnow/isms-builder/issues/70)).

## Ehitamine lähtekoodist (valikuline)

Võtke failis `docker-compose.yml` plokk `build:` kommentaaridest välja ja käivitage
`docker compose up -d --build`.

## Miks mitte lihtsalt ise ehitada?

Õiglane küsimus: kui tõmmise ise ehitamine võtab vaid umbes 2 minutit — miks üldse avaldada
valmis GHCR-i tõmmist? Vastus: ehitusaeg on harva tegelik takistus, mitmel põhjusel — mõned neist on
ISMS-i ja vastavuse tööriista puhul eriti olulised:

1. **Seadistusaeg enne ehitamist.** Kellel on vaja tööriista vaid hinnata, sellel pole sageli
   töötavat Dockeri ehituskeskkonda valmis — see võtab rohkem aega kui ehitus ise.
2. **Usaldus ehitusprotsessi vastu.** `Dockerfile` tõmbab võrgust alustõmmiseid ja pakette. Ise
   ehitades peate usaldama kõiki neid ülesvoolu allikaid — ühe hoolikalt hallatud, allkirjastatud
   tõmmise asemel (vt päritolu kontrolli eespool).
3. **Reprodutseeritavus.** Ise ehitatud tõmmis võib ametlikust ettearvamatult erineda võrgu
   ajalõppude, liikuvate `latest`-siltide või ettevõtte puhverserverite tõttu. GHCR-i tõmmis on
   teada, fikseeritud olek.
4. **Dockeri tavapärane ootus.** Dockeriga on tavajuhtum „tõmba ja käivita“, mitte „klooni ja ehita“.
5. **Vastavuse ja auditi kontekst (siin eriti oluline)**: paljudes organisatsioonides ei tohi
   arendajad lihtsalt suvalisi Dockerfile'e ehitada ega alustõmmiseid võrgust tõmmata — kinnitatud,
   allkirjastatud tõmmis registrist on sageli ainus praktiline ja auditeeritav tee. ISMS-i tööriista
   puhul, mis töötab just sellistes keskkondades, ei ole allkirjastatud GHCR-i tõmmis ainult
   mugavam — see vastab ka projekti enda rõhuasetusele jälgitavale päritolule.
