# Contribuer

*🇩🇪 [Deutsch](Mitwirken) · 🇬🇧 [English](Contributing-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](Contributing-nl) · 🇭🇺 [Magyar](Contributing-hu) · 🇪🇪 [Eesti](Contributing-et)*

Les contributions sont les bienvenues ! La référence complète est
[CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
dans le dépôt — cette page en est la version courte.

## Pour commencer

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # adjust JWT_SECRET
npm start
```

## Avant de pousser (push)

La CI échoue de façon stricte sur trois points. Vérifiez les trois d'un coup :

```bash
npm run preflight
```

C'est volontairement identique à ce que la CI contrôle réellement :

| Étape | Commande |
|---|---|
| Suite de tests | `npm test` |
| Contrôle de la dépendance figée | `pdf-parse` doit être exactement `1.1.1` (voir `PINNED-DEPS.md`) |
| Audit de sécurité | `npm audit --audit-level=high` |

**Automatisation facultative** : un hook `pre-push` est fourni dans `.githooks/` — activez-le une
fois par copie de travail avec `git config core.hooksPath .githooks`. Dès lors, chaque `git push`
exécute d'abord le preflight ; pour passer outre une seule fois : `git push --no-verify`.

## Règles de développement

- **Tous les tests doivent réussir** avant d'ouvrir une PR — exécutez `npm run preflight`
- **Pas de nouvelle fonction sans test** — ajoutez un fichier de test dans `tests/` pour chaque
  nouveau module
- **Un fichier de routes par module** — les nouveaux modules vont dans `server/routes/yourmodule.js`
- **Un fichier de stockage par module** — l'accès aux données va dans
  `server/db/yourmoduleStore.js`
- **Pas de secrets dans le code** — utilisez les variables `.env`, ne codez jamais d'identifiants en
  dur
- **Suppression logique uniquement** — ne supprimez jamais définitivement des enregistrements des
  stockages sans action d'administration dédiée de suppression définitive

## Une faille de sécurité ?

**Merci de ne pas ouvrir de ticket public** — utilisez plutôt le [signalement privé de
vulnérabilités](https://github.com/coolstartnow/isms-builder/security/advisories/new).
[SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md) décrit le
périmètre, la protection des chercheurs de bonne foi et ce qu'il faut raisonnablement attendre.

## Bon premier ticket

Cherchez dans le suivi les tickets portant l'étiquette
[`good first issue`](https://github.com/coolstartnow/isms-builder/issues?q=label%3A%22good+first+issue%22).
