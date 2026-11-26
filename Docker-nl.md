# Docker: het image gebruiken en omgevingsvariabelen

*🇩🇪 [Deutsch](Docker) · 🇬🇧 [English](Docker-en) · 🇫🇷 [Français](Docker-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](Docker-hu) · 🇪🇪 [Eesti](Docker-et)*

## Het gepubliceerde image

Elke release wordt gepubliceerd als GitHub Package in het GitHub Container Registry, voor
`linux/amd64` en `linux/arm64` — met de tags `:latest` en `:<version>` (bijv. `:1.80.1`):

```bash
docker compose up -d
# App runs at http://localhost:3000
```

Of zonder Compose (`data/` moet een bind mount zijn — gegevens worden nooit in het image
opgenomen):

```bash
docker run -d --name isms-builder -p 3000:3000 \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -v "$PWD/data:/app/data" \
  ghcr.io/coolstartnow/isms-builder:latest
```

Dit is de standaard: gegevens worden als gewone JSON-bestanden in `./data` opgeslagen — er is geen
databasecontainer nodig. Aanbevolen opzet voor kleine teams.

**Controle van de ondertekende herkomst**: elk image draagt een ondertekende
build-herkomstverklaring die bewijst dat het daadwerkelijk uit deze repository is gebouwd via
GitHub Actions:

```bash
gh attestation verify oci://ghcr.io/coolstartnow/isms-builder:latest --owner coolstartnow
```

## PostgreSQL of MariaDB gebruiken in plaats van JSON

Het image ondersteunt dit direct, maar er is een tweede container nodig (de eigenlijke database)
plus een handvol omgevingsvariabelen die de app vertellen hoe die te bereiken. **Belangrijk als u
alleen het image hebt opgehaald** (`docker pull ghcr.io/coolstartnow/isms-builder`) zonder deze
repository te klonen: `docker-compose.yml` en `.env.example`, waar deze variabelen verder staan
beschreven, zitten in de Git-repository en niet in het image zelf. Deze pagina bestaat precies
daarom.

Het `isms-builder`-image bevat nooit zelf een databaseserver — `postgres:17` (of `mariadb:11`) is
een volkomen generieke, lege database-engine van Docker Hub die niets weet van de tabellen van dit
project. Die tabellen (risico's, bedrijfsmiddelen, SoA-maatregelen enz.) worden automatisch door de
applicatie zelf aangemaakt zodra die start en een lege database aantreft — geen handmatige
SQL-import, geen aparte migratiestap.

Twee containers, één gedeeld Docker-netwerk, en daarna krijgt de app te horen waar de database
staat:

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

Voor MariaDB: vervang `postgres:17-alpine` door `mariadb:11`, gebruik de variabelen
`MARIADB_DATABASE` / `MARIADB_USER` / `MARIADB_PASSWORD` in stap 2 en
`STORAGE_BACKEND=mariadb` / `DB_PORT=3306` in stap 3.

**Compose-gebruikers krijgen dit gratis**: `docker-compose.yml` bevat al de serviceprofielen
`mariadb` en `postgres` (standaard uitgecommentarieerd, met uitleg van de variabelen) —
`docker compose --profile postgres up -d` start beide containers automatisch aan elkaar gekoppeld,
zonder handmatig netwerk of wachtwoord overtypen.

## Overzicht van omgevingsvariabelen

| Variabele | Doel |
|---|---|
| `JWT_SECRET` | *(verplicht)* Geheim voor JWT-ondertekening — gebruik minstens 32 willekeurige tekens (`openssl rand -hex 32`). In de container (`NODE_ENV=production`) start de server sinds 1.80.1 niet met een ontbrekend, kort of voorbeeldgeheim (bijv. `CHANGE_ME_…` uit `.env.docker`) |
| `PORT` | HTTP/HTTPS-luisterpoort, standaard `3000` |
| `STORAGE_BACKEND` | `json` (standaard), `sqlite`, `postgres`/`pg` of `mariadb` |
| `DB_HOST` | Hostnaam van de databasecontainer — op een gedeeld netwerk gewoon de `--name` |
| `DB_PORT` | `5432` voor PostgreSQL, `3306` voor MariaDB |
| `DB_USER` / `DB_PASS` / `DB_NAME` | Moeten overeenkomen met wat u op de databasecontainer hebt ingesteld |
| `SSL_CERT_FILE` / `SSL_KEY_FILE` | Paden naar TLS-certificaat/-sleutel → schakelt HTTPS in |
| `DATA_DIR` | Overschrijft de gegevensmap (voor Docker-volumes), standaard `./data` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | SMTP voor e-mailmeldingen |

De volledige, onderling verwijzende lijst van **alle** omgevingsvariabelen die dit project kent
(inclusief SSL, vertrouwen in een reverse proxy, SMTP, 2FA en meer) staat in
[`.env.example`](https://github.com/coolstartnow/isms-builder/blob/main/.env.example) in de
repository.

### Nieuw met 1.85 (bèta)

Nieuwe, optionele variabelen: `AI_PROVIDER`, `NETBOX_TOKEN`, `AUDIT_HMAC_KEY` / `AUDIT_HMAC_KEY_FILE`
(sleutel van de bewijsbescherming buiten de gegevensmap), `AUDIT_LOG_MAX`,
`API_TOKEN_RATE_PER_MIN`. **Behoud het datavolume**, ook met PostgreSQL of MariaDB: API-tokens,
webhooks, logo, sync-accounts en sessies staan altijd in `DATA_DIR`.

## Hoe wordt het databaseschema aangemaakt?

Noch `postgres:17` noch `mariadb:11` weet iets van dit project — het zijn generieke, lege
database-engines. Er is geen SQL-dump om te importeren en geen apart migratiecommando. In plaats
daarvan maakt de applicatiecode zelf
([`server/db/knexDatabase.js`](https://github.com/coolstartnow/isms-builder/blob/main/server/db/knexDatabase.js))
alle benodigde tabellen aan zodra de container start en een lege database aantreft — via
`hasTable()`/`createTable()`, voordat de app HTTP-verzoeken accepteert. Dat maakt het idempotent:
de eerste start bouwt het volledige schema, elke latere herstart tegen dezelfde database doet
onzichtbaar niets. In de praktijk gecontroleerd met SQLite, MariaDB 11 en PostgreSQL 17 (zie
[#70](https://github.com/coolstartnow/isms-builder/issues/70)).

## Bouwen vanuit de broncode (optioneel)

Haal de commentaartekens van het `build:`-blok in `docker-compose.yml` weg en voer
`docker compose up -d --build` uit.

## Waarom niet gewoon zelf bouwen?

Terechte vraag: als het zelf bouwen van het image maar ongeveer 2 minuten kost — waarom dan een
kant-en-klaar GHCR-image publiceren? Het antwoord: bouwtijd is zelden het echte obstakel, om
meerdere redenen — sommige daarvan wegen extra zwaar voor een ISMS- en nalevingshulpmiddel:

1. **Insteltijd vóór het bouwen.** Wie het hulpmiddel alleen wil beoordelen, heeft vaak geen
   werkende Docker-buildomgeving klaar — dat kost meer tijd dan het bouwen zelf.
2. **Vertrouwen in het bouwproces.** Een `Dockerfile` haalt basisimages en pakketten van het
   netwerk. Zelf bouwen betekent al die bronnen vertrouwen — in plaats van alleen het ene
   zorgvuldig beheerde, ondertekende image (zie de herkomstcontrole hierboven).
3. **Reproduceerbaarheid.** Een zelfgebouwd image kan onvoorspelbaar afwijken van het officiële
   door netwerkstoringen, verschuivende `latest`-tags of bedrijfsproxy's. Een GHCR-image is een
   bekende, vaste toestand.
4. **De standaardverwachting bij Docker.** "Ophalen en draaien" is het normale geval bij Docker,
   niet "klonen en bouwen".
5. **Compliance- en auditcontext (hier extra relevant)**: in veel organisaties mogen ontwikkelaars
   niet zomaar willekeurige Dockerfiles bouwen en basisimages van het netwerk halen — een
   goedgekeurd, ondertekend image uit een registry is vaak de enige praktische en controleerbare
   weg. Voor een ISMS-hulpmiddel dat precies in zulke omgevingen draait, is het ondertekende
   GHCR-image niet alleen handiger — het sluit aan bij de nadruk die het project zelf legt op
   traceerbare herkomst.
