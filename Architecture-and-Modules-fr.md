# Architecture et modules

*🇩🇪 [Deutsch](Architektur-und-Module) · 🇬🇧 [English](Architecture-and-Modules-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](Architecture-and-Modules-nl) · 🇭🇺 [Magyar](Architecture-and-Modules-hu) · 🇪🇪 [Eesti](Architecture-and-Modules-et)*

## Structure du code

```
server/
  index.js          — Express app setup, router mounts
  auth.js           — JWT auth, RBAC ranks, session
  routes/            — 39 Express route modules (one per domain)
  db/                 — Data stores (jsonStore / sqliteStore / orgSettingsStore / …)
  ai/                 — AI client (Ollama or OpenAI-compatible), semantic search, drafts
  sso/                — OpenID Connect and LDAP sign-in (1.85, beta)
  api/                — API tokens and webhooks (1.85, beta)
  audit/              — evidence protection: audit chain, seals, verification (1.85, beta)
  integrations/       — NetBox asset sync (1.85, beta)
  catalogs/           — built-in control catalogues as JSON packs (1.85, beta)
  reports.js          — Report generation logic
ui/
  index.html          — SPA shell (Atlassian Dark Theme)
  app.js              — all render functions, ~20,600 lines vanilla JS
  style.css           — CSS variables, dark theme
data/                 — JSON files / SQLite DB (gitignored)
docs/
  ISMS-build-documentation.md  — full architecture reference
  architecture/                — C4 diagrams, data model, OpenAPI 3.0.3 spec
tests/                 — Jest + Supertest + headless Chrome (about 2,150 tests in 180 suites)
```

- **Authentification :** cookie JWT (`sm_session`), mots de passe bcrypt, 2FA TOTP (imposable à
  toute l'organisation)
- **RBAC :** `reader` → `editor` / `dept_head` → `contentowner` / `auditor` → `admin`
- **Persistance :** fichiers JSON (par défaut/démo) ou SQLite/MariaDB/PostgreSQL via Knex
- **IA :** Ollama local facultatif (nomic-embed-text) ; la recherche par mots-clés reste toujours
  disponible en repli
- **Journal d'audit :** chaque action de création, modification, suppression et connexion est
  enregistrée, filtrable et exportable
- **Nouveau avec la 1.85 (bêta) :** authentification unique (OIDC) et LDAP/AD, IA via Ollama ou un
  serveur compatible OpenAI, journal d'audit en option sous forme de chaîne HMAC détectant les manipulations

Voir [`docs/architecture/`](https://github.com/coolstartnow/isms-builder/tree/main/docs/architecture)
dans le dépôt pour les diagrammes C4, le modèle de données complet et la spécification OpenAPI
3.0.3 (environ 300 opérations).

## Aperçu des modules

| Module | Description | Normes |
|---|---|---|
| **Gestion des politiques** | CRUD de modèles, versionnage, cycle de vie (brouillon → relecture → approuvé → archivé), hiérarchie d'espaces, pièces jointes | ISO 27001 §5 |
| **Déclaration d'applicabilité (SoA)** | 147 mesures intégrées dans 5 référentiels (BSI IT-Grundschutz, NIS2 de l'UE, EUCS, règlement européen sur l'IA, CRA) plus les mesures ISO 27001 / 9000 / 9001 que vous importez vous-même (jamais fournies) ; avec la 1.85 (bêta), six catalogues supplémentaires avec 1 988 mesures — au total 15 référentiels et plus de 2 100 mesures fournies ; édition directe, analyse des écarts, correspondances croisées | ISO 27001 A / BSI / NIS2 / EUCS / EUAI / ISO 9001 / CRA |
| **Registre des mesures** | Un seul registre pour les traitements de risques, les actions sur constats, les mesures de gouvernance et les MTO — responsable, échéance, statut, preuve ; attribuable aux mesures du SoA, aux constats et aux risques ; les données antérieures sont reprises lors de la mise à jour | ISO 27001 §6.1.3 / RGPD art. 32 |
| **Gestion des risques** | Registre des risques, plans de traitement (conservés dans le registre des mesures), rôle d'auditeur | ISO 27001 §6.1 |
| **Objectifs de sécurité** | Suivi d'indicateurs avec barres de progression, intégration au calendrier | ISO 27001 §6.2 |
| **RGPD et vie privée** | Registre des traitements, contrats de sous-traitance, AIPD, MTO, file des demandes des personnes concernées, minuteur de 72 h, journal des suppressions avec alertes par e-mail | RGPD art. 13–35 |
| **Gestion des actifs** | Registre des actifs, types d'actifs modifiables, objectifs de protection (CIA + authenticité) avec héritage des dépendances, niveaux de classification, suivi de fin de vie | ISO 27001 A.5.9–5.12 |
| **BCM / PCA** | Analyse d'impact sur l'activité, plans de continuité, exercices | ISO 27001 A.5.29–5.30 / NIS2 |
| **Dossiers de formation** | Catalogue de formations, suivi des réalisations, dépôt de certificats | ISO 27001 A.6.3 |
| **Gestion des fournisseurs** | Registre des fournisseurs, planification des audits, évaluation des risques | ISO 27001 A.5.19–5.22 |
| **Juridique et contrats** | Contrats, accords de confidentialité, politiques de confidentialité, calendrier d'échéances | |
| **Boîte de réception des incidents** | Boîte du RSSI + formulaire de signalement public (sans connexion) | NIS2 / BSI |
| **Gouvernance** | Revues de direction, comptes rendus de réunion, mesures de gouvernance (conservées dans le registre des mesures) | ISO 27001 §9.3 |
| **Rapports** | Matrice de conformité (mesure × entité), rapport d'écarts, cycles de revue, export CSV | |
| **Constats d'audit** | Registre des constats (ÉTAT ACTUEL → CIBLE → risque → recommandation), plans d'action, suivi de la gravité et du statut, référence FIND-AAAA-NNNN | ISO 27001 §9.2 |
| **Gestion des audits** | Audits avec listes de contrôle, constats issus de non-conformités, programme d'audit annuel (plan trimestriel, approbation), calendrier et tableau de bord, export CSV/PDF | ISO 27001 §9.2, ISO 19011 |
| **Accusés de réception des politiques** | Diffusion vérifiable des politiques au personnel et confirmation de la prise de connaissance, preuve d'audit centrale | ISO 27001 7.3, A.6.3 |
| **NIS2** | Liste de contrôle de gouvernance de l'art. 21 (30 points) et délais de déclaration de l'art. 23 avec alertes automatiques | NIS2 art. 21 / 23 |
| **Calendrier** | Un seul calendrier pour les échéances de tous les modules : mesures, traitements de risques, audits, revues, contrats, formations | |
| **Guide (Guidance)** | Manuel intégré et base de connaissances (guides de modules, guides par rôle, documents propres) avec recherche, en cinq langues | |
| **Application mobile (Android)** | Application Android distincte, fonctionne hors ligne et se synchronise avec le serveur par Wi-Fi ou par fichier : comptes de synchronisation avec droits par module, mise en place par code QR ; nécessite `STORAGE_BACKEND=json`. Pas encore publiée : si vous souhaitez l'essayer au préalable, contactez-nous via le [site du projet](https://www.isms-builder.com/#contact) | |
| **Traçabilité** | Chaque enregistrement est lié aux mesures du SoA et aux documents de politique — dans les deux sens | |
| **Recherche sémantique** | Recherche par IA locale via Ollama (nomic-embed-text) avec repli sur les mots-clés | |
| **Multi-entités** | Arborescence de la structure du groupe, applicabilité par entité pour les mesures et les politiques | |
| **Interface multilingue et données de démonstration** | Interface complète, contenus de démonstration et documentation des modules en 🇩🇪 DE / 🇬🇧 EN / 🇫🇷 FR / 🇳🇱 NL / 🇭🇺 HU / 🇪🇪 ET | |
| **Authentification unique et LDAP** *(1.85, bêta)* | OpenID Connect (Entra ID, Keycloak, Authentik, Okta…) et LDAP/AD ; rôles issus des groupes ; les comptes locaux ne sont jamais repris | |
| **Jetons d'API et webhooks** *(1.85, bêta)* | Jetons avec droits par module pour n8n, Make, Node-RED ou des scripts ; webhooks signés et sobres en données | |
| **Intégrations** *(1.85, bêta)* | Synchronisation des actifs NetBox (lecture seule), interface d'IA Ollama ou compatible OpenAI, Nextcloud/WebDAV ; ordre des onglets réglable | |
| **Protection des preuves** *(1.85, bêta)* | Journal d'audit détectant les manipulations (chaîne HMAC, sceaux, vérification sans connexion), protection contre la suppression | |
| **Catalogues fournis** *(1.85, bêta)* | NIST CSF 2.0 (avec renvois vers ISO 27001), HIPAA Security Rule, AU ISM / Essential Eight, règlement d'exécution NIS2, HU MK 7/2024 — désactivés par défaut | NIST CSF / HIPAA / NIS2 |

La documentation détaillée par module (DE/EN/FR/NL/HU) se trouve dans le dépôt sous
[`docs/module-*.md`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

## ⚠ Important : les mesures ISO doivent être installées manuellement

**ISO 27001:2022, ISO 9000:2015 et ISO 9001:2015** sont des normes protégées par le droit d'auteur,
publiées par l'ISO. Les définitions des mesures (titres, descriptions, texte des exigences) ne sont
**pas incluses** dans ce logiciel et ne doivent pas être redistribuées sans licence ISO valide.

Les modules SoA pour ISO 27001, ISO 9000 et ISO 9001 sont donc livrés sans contenu de mesures — l'
administrateur doit l'importer manuellement (se procurer une copie sous licence, préparer un
fichier JSON, exécuter `bash scripts/import-iso-controls.sh path/to/iso-controls.json`).
Référentiels utilisables **sans** licence ISO : BSI IT-Grundschutz, NIS2 de l'UE, EUCS, règlement
européen sur l'IA et CRA — fondés sur la législation de l'UE accessible au public et sur des
publications fédérales allemandes, entièrement préinstallés. Avec la 1.85 (bêta), d'autres catalogues issus de sources publiques sont
fournis comme paquets facultatifs (NIST CSF 2.0, HIPAA Security Rule, AU ISM / Essential Eight,
règlement d'exécution NIS2, HU MK 7/2024), chacun avec sa source et sa licence.

### Catalogues fournis : sources et licences (1.85, bêta)

Chaque catalogue indique dans la DdA sa source, sa version, sa licence et l’attribution. En bref :

- **NIST CSF 2.0** — republié avec l’autorisation du National Institute of Standards and Technology (NIST CSWP 29) ; les renvois vers ISO 27001 sont des identifiants du NIST, sans texte ISO
- **HIPAA Security Rule** — 45 CFR §§ 164.308–164.316 tel que publié dans le Code of Federal Regulations (réglementation fédérale américaine) ; pas une version officielle
- **AU ISM / Essential Eight** — © Commonwealth of Australia (Australian Signals Directorate), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ; les armoiries sont exclues
- **Règlement d’exécution (UE) 2024/2690 (NIS2)** — © Union européenne, [EUR-Lex](https://eur-lex.europa.eu), réutilisation selon la décision 2011/833/UE ; seul le Journal officiel fait foi
- **HU MK 7/2024** — norme juridique hongroise, non protégée par le droit d’auteur ; seule la version du Magyar Közlöny fait foi ; titres courts anglais traduits par nos soins
