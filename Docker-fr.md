# Docker : utiliser l'image et les variables d'environnement

*🇩🇪 [Deutsch](Docker) · 🇬🇧 [English](Docker-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](Docker-nl) · 🇭🇺 [Magyar](Docker-hu) · 🇪🇪 [Eesti](Docker-et)*

## L'image publiée

Chaque version est publiée comme paquet GitHub dans le GitHub Container Registry, pour
`linux/amd64` et `linux/arm64` — avec les étiquettes `:latest` et `:<version>` (p. ex. `:1.80.1`) :

```bash
docker compose up -d
# App runs at http://localhost:3000
```

Ou sans Compose (`data/` doit être un montage lié — les données ne sont jamais intégrées dans
l'image) :

```bash
docker run -d --name isms-builder -p 3000:3000 \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -v "$PWD/data:/app/data" \
  ghcr.io/coolstartnow/isms-builder:latest
```

C'est la configuration par défaut : les données sont stockées sous forme de simples fichiers JSON
dans `./data` — aucun conteneur de base de données n'est nécessaire. Configuration recommandée
pour les petites équipes.

**Vérification de la provenance signée** : chaque image porte une attestation de provenance de
construction signée, qui prouve qu'elle a bien été construite à partir de ce dépôt via GitHub
Actions :

```bash
gh attestation verify oci://ghcr.io/coolstartnow/isms-builder:latest --owner coolstartnow
```

## Utiliser PostgreSQL ou MariaDB au lieu de JSON

L'image le prend en charge d'emblée, mais il faut un second conteneur (la base de données
proprement dite) ainsi que quelques variables d'environnement qui indiquent à l'application comment
l'atteindre. **Important si vous avez seulement tiré l'image**
(`docker pull ghcr.io/coolstartnow/isms-builder`) sans cloner ce dépôt : `docker-compose.yml` et
`.env.example`, où ces variables sont documentées par ailleurs, se trouvent dans le dépôt Git et
non dans l'image elle-même. Cette page existe précisément pour cette raison.

L'image `isms-builder` n'embarque jamais de serveur de base de données — `postgres:17` (ou
`mariadb:11`) est un moteur de base de données générique et vide de Docker Hub, qui ne connaît
rien des tables de ce projet. Ces tables (risques, actifs, mesures du SoA, etc.) sont créées
automatiquement par l'application elle-même dès qu'elle démarre et trouve une base vide — pas
d'import SQL manuel, pas d'étape de migration séparée.

Deux conteneurs, un réseau Docker partagé, puis on indique à l'application où trouver la base :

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

Pour MariaDB : remplacez `postgres:17-alpine` par `mariadb:11`, utilisez ses variables
`MARIADB_DATABASE` / `MARIADB_USER` / `MARIADB_PASSWORD` à l'étape 2, et
`STORAGE_BACKEND=mariadb` / `DB_PORT=3306` à l'étape 3.

**Avec Compose, c'est déjà prévu** : `docker-compose.yml` fournit déjà les profils de service
`mariadb` et `postgres` (commentés par défaut, avec l'explication des variables) —
`docker compose --profile postgres up -d` démarre les deux conteneurs câblés ensemble
automatiquement, sans réseau manuel ni copie de mot de passe.

## Référence des variables d'environnement

| Variable | Rôle |
|---|---|
| `JWT_SECRET` | *(obligatoire)* Secret pour la signature des JWT — au moins 32 caractères aléatoires (`openssl rand -hex 32`). Dans le conteneur (`NODE_ENV=production`), le serveur ne démarre pas, depuis la version 1.80.1, avec un secret absent, trop court ou factice (p. ex. `CHANGE_ME_…` de `.env.docker`) |
| `PORT` | Port d'écoute HTTP/HTTPS, `3000` par défaut |
| `STORAGE_BACKEND` | `json` (par défaut), `sqlite`, `postgres`/`pg` ou `mariadb` |
| `DB_HOST` | Nom d'hôte du conteneur de base de données — sur un réseau partagé, simplement son `--name` |
| `DB_PORT` | `5432` pour PostgreSQL, `3306` pour MariaDB |
| `DB_USER` / `DB_PASS` / `DB_NAME` | Doivent correspondre à ce que vous avez défini sur le conteneur de base de données |
| `SSL_CERT_FILE` / `SSL_KEY_FILE` | Chemins du certificat/de la clé TLS → active HTTPS |
| `DATA_DIR` | Remplace le répertoire de données (pour les volumes Docker), `./data` par défaut |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | SMTP pour les alertes par e-mail |

La liste complète et recoupée de **toutes** les variables d'environnement que comprend ce projet
(y compris SSL, confiance dans le proxy inverse, SMTP, 2FA, etc.) se trouve dans
[`.env.example`](https://github.com/coolstartnow/isms-builder/blob/main/.env.example) dans le
dépôt.

### Nouveau avec la 1.85 (bêta)

Nouvelles variables facultatives : `AI_PROVIDER`, `NETBOX_TOKEN`, `AUDIT_HMAC_KEY` / `AUDIT_HMAC_KEY_FILE`
(clé de la protection des preuves hors du répertoire de données), `AUDIT_LOG_MAX`,
`API_TOKEN_RATE_PER_MIN`. **Conservez le volume de données**, même avec PostgreSQL ou MariaDB : jetons d'API,
webhooks, logo, comptes de synchronisation et sessions sont toujours stockés dans `DATA_DIR`.

## Comment le schéma de la base est-il créé ?

Ni `postgres:17` ni `mariadb:11` ne savent quoi que ce soit de ce projet — ce sont des moteurs de
base de données génériques et vides. Il n'y a ni vidage SQL à importer ni commande de migration
séparée. C'est le code de l'application lui-même
([`server/db/knexDatabase.js`](https://github.com/coolstartnow/isms-builder/blob/main/server/db/knexDatabase.js))
qui crée toutes les tables nécessaires dès que le conteneur démarre et trouve une base vide — via
`hasTable()`/`createTable()`, avant que l'application n'accepte des requêtes HTTP. Le processus est
donc idempotent : le premier démarrage construit le schéma complet, chaque redémarrage suivant sur
la même base ne fait rien de visible. Vérifié en conditions réelles avec SQLite, MariaDB 11 et
PostgreSQL 17 (voir [#70](https://github.com/coolstartnow/isms-builder/issues/70)).

## Construire depuis les sources (facultatif)

Décommentez le bloc `build:` dans `docker-compose.yml` et exécutez
`docker compose up -d --build`.

## Pourquoi ne pas simplement le construire soi-même ?

Question légitime : si construire l'image soi-même ne prend qu'environ 2 minutes, pourquoi publier
une image GHCR toute faite ? La réponse : le temps de construction est rarement le vrai obstacle,
pour plusieurs raisons — dont certaines comptent tout particulièrement pour un outil de SMSI et de
conformité :

1. **Le temps de préparation avant la construction.** Quelqu'un qui évalue simplement l'outil n'a
   souvent pas d'environnement de construction Docker prêt — cela coûte plus de temps que la
   construction elle-même.
2. **La confiance dans le processus de construction.** Un `Dockerfile` récupère des images de base
   et des paquets sur le réseau. Le construire soi-même, c'est faire confiance à chacune de ces
   sources amont — au lieu d'une seule image soignée et signée (voir la vérification de provenance
   ci-dessus).
3. **La reproductibilité.** Une image construite soi-même peut s'écarter de façon imprévisible de
   l'image officielle à cause de délais réseau, d'étiquettes `latest` mouvantes ou de proxys
   d'entreprise. Une image GHCR est un état connu et fixe.
4. **L'attente habituelle avec Docker.** « Tirer et exécuter » est le cas normal avec Docker, pas
   « cloner et construire ».
5. **Contexte de conformité et d'audit (particulièrement pertinent ici)** : dans de nombreuses
   organisations, les développeurs n'ont pas le droit de construire des Dockerfile quelconques et de
   récupérer des images de base sur le réseau — une image approuvée et signée issue d'un registre est
   souvent la seule voie praticable et vérifiable. Pour un outil de SMSI qui fonctionne justement
   dans ces environnements, l'image GHCR signée n'est pas seulement plus commode — elle correspond à
   l'accent que le projet met lui-même sur une provenance traçable.
