# FAQ

*🇩🇪 [Deutsch](FAQ) · 🇬🇧 [English](FAQ-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](FAQ-nl) · 🇭🇺 [Magyar](FAQ-hu) · 🇪🇪 [Eesti](FAQ-et)*

### ISMS Builder est-il un service hébergé ?

Non. ISMS Builder est uniquement auto-hébergé — pas de cloud, pas d'abonnement SaaS, pas de
service géré. Le déploiement, TLS, le durcissement, les sauvegardes, les mises à jour et le
contrôle d'accès vous incombent. Voir [Accueil](Home-fr) pour l'usage prévu et le périmètre
complets.

### ISMS Builder est-il un outil GRC ?

Oui. Outre le cœur SMSI (politiques, DdA, risques, actifs, mesures), il couvre la gouvernance
(revues de direction, accusés de lecture des politiques, programmes d'audit), les risques (registre
des risques, BIA, fournisseurs) et la conformité (plusieurs référentiels avec renvois, RGPD, délais
de notification NIS2, preuves d'audit). La 1.85 (bêta) ajoute NIST CSF 2.0, la HIPAA Security Rule
et un journal d'audit détectant les manipulations.

### ISMS Builder est-il multi-clients (multi-tenant) ?

Pas pour l'instant. Une installation sert une organisation ; une structure de groupe (holding et
filiales) se représente avec les *Entités*. Plusieurs organisations — par exemple les clients d'un
consultant — fonctionnent dans des instances séparées, p. ex. un conteneur Docker avec son propre
répertoire de données chacun.

### Puis-je travailler hors ligne, p. ex. en déplacement ?

Oui, avec l'application Android : elle fonctionne hors ligne et se synchronise avec le serveur par
Wi-Fi ou par un fichier d'échange (synchronisation mobile, nécessite `STORAGE_BACKEND=json`).
L'application n'est pas encore publiée.

### ISMS Builder remplace-t-il une certification ou un conseil juridique ?

Non. L'outil aide à organiser et à documenter le travail vers ISO 27001, NIS2, RGPD et BSI
IT-Grundschutz — l'évaluation proprement dite reste de votre ressort et de celui de votre
auditeur.

### Quel est le moyen le plus rapide de démarrer ?

Le plus simple : l'image Docker publiée, voir [Docker : utiliser l'image et les variables
d'environnement](Docker-fr). Pour une installation Node.js locale sans Docker :

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # set JWT_SECRET to a long random value: openssl rand -hex 32
npm start
```

Connectez-vous avec `admin@example.com` / `adminpass` — changez le mot de passe immédiatement.
Avec `NODE_ENV=production` (toujours le cas dans l'image Docker), le serveur ne démarre pas, depuis
la version 1.80.1, si `JWT_SECRET` est absent, trop court ou factice.

### Pourquoi les mesures de sécurité ISO 27001 ne sont-elles pas incluses ?

Parce que ISO 27001, ISO 9000 et ISO 9001 sont des normes protégées par le droit d'auteur qui ne
peuvent pas être redistribuées sans licence. BSI IT-Grundschutz, NIS2, EUCS, le règlement européen
sur l'IA et le CRA sont en revanche entièrement préinstallés, car ils reposent sur une législation
accessible au public. Détails : [Architecture et modules](Architecture-and-Modules-fr).

### Comment passer des données de démonstration à une utilisation réelle en production ?

On ne passe pas : **la démo et la production ne sont jamais mélangées.** La production est
toujours une **nouvelle installation** — créez une nouvelle instance (`STORAGE_BACKEND=json` est le
choix recommandé par défaut), créez votre propre administrateur et définissez vos propres secrets.
*Demo Reset* et *Demo Import* sont des fonctions de l'instance de démonstration uniquement et ne
servent ni de sauvegarde, ni de restauration, ni de migration ; *Demo Import* ne fonctionne qu'avec
`STORAGE_BACKEND=json`. Pour faire passer une instance JSON existante à SQLite, MariaDB ou
PostgreSQL, utilisez `node tools/migrate-json-to-knex.js` (étapes dans la section « Umstellung » de
[`docs/ISMS-build-documentation.md`](https://github.com/coolstartnow/isms-builder/blob/main/docs/ISMS-build-documentation.md)).

### Où signaler des bogues ou des failles de sécurité ?

Les bogues et demandes de fonctions ordinaires : [GitHub Issue](https://github.com/coolstartnow/isms-builder/issues).
**Merci de ne pas signaler les failles de sécurité publiquement** — utilisez plutôt le [signalement
privé de vulnérabilités](https://github.com/coolstartnow/isms-builder/security/advisories/new) ;
détails dans [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md).

### Qui maintient le projet, et quel est le délai de réponse ?

Une personne, en plus d'un emploi à temps plein. Les tickets et les discussions reçoivent en
général une réponse sous quelques jours ; les signalements de sécurité sont traités en priorité.
Pour des délais fixes ou des temps de réponse garantis, un éditeur commercial est la
recommandation honnête.
