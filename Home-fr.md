# ISMS Builder — Wiki

*🇩🇪 [Deutsch](Home) · 🇬🇧 [English](Home-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](Home-nl) · 🇭🇺 [Magyar](Home-hu) · 🇪🇪 [Eesti](Home-et)*

**ISMS Builder** est une **plateforme GRC auto-hébergée** (gouvernance, risques et conformité)
dont le cœur est un système de management de la sécurité de l'information (SMSI). Elle couvre tout
le cycle de conformité — politiques, risques, actifs, fournisseurs, audits et incidents jusqu'aux
preuves d'audit — pour ISO 27001:2022, NIS2, RGPD, BSI IT-Grundschutz, ISO 22301 et d'autres
référentiels comme NIST CSF 2.0 et la HIPAA Security Rule (avec la 1.85, en bêta), avec des renvois
entre eux.

**Pas de cloud. Pas d'abonnement SaaS. Vos données restent sur votre serveur.**

> Conçu pour les PME, les équipes informatiques et les consultants qui ont besoin d'un véritable
> outil GRC/SMSI sans contrat de fournisseur à cinq chiffres.

> **Version de sécurité 1.84.1 – veuillez mettre à jour.** La 1.84.1 n’est **pas une version fonctionnelle** : elle
> corrige des failles de sécurité ([avis de sécurité](https://github.com/coolstartnow/isms-builder/security/advisories)) et d’autres faiblesses (limitation du signalement public
> d’incidents, pas de données de démonstration en production, liens fournisseurs expirés) et apporte une mise à jour sûre (`update.sh`). Les nouvelles fonctions viendront avec
> la prochaine version fonctionnelle. **Mettez à jour uniquement avec `update.sh` ou via Docker
> (`docker compose pull && docker compose up -d`)** – n’extrayez jamais un ZIP du code source sur l’application et
> n’utilisez pas `git pull`, sinon des fichiers de démonstration écrasent vos données. Guide :
> [Mise à jour (à partir de la 1.84.1)](https://github.com/coolstartnow/isms-builder/blob/main/docs/module-update.fr.md) ·
> [Version 1.84.1](https://github.com/coolstartnow/isms-builder/releases/tag/v1.84.1)

> **Avec la 1.85 (bêta) :** authentification unique et LDAP, jetons d'API et webhooks, synchronisation
> NetBox, interface d'IA locale au choix, journal d'audit détectant les manipulations et nouveaux
> catalogues de mesures — voir **[Aperçu 1.85](Preview-1.85-Beta-fr)**.

## Usage prévu et périmètre

Ce projet est né comme outil de travail d'une seule personne en charge d'un SMSI, puis s'est
développé. Il est open source parce que ce travail peut être utile à d'autres — et non parce qu'il
s'agirait d'un produit commercial déguisé.

- **Pour qui il est conçu** : une petite équipe SMSI — souvent une seule personne, parfois
  quelques-unes — qui rédige et tient à jour la documentation d'un système de management :
  politiques, risques, actifs, mesures de sécurité, preuves.
- **Ce qu'il attend de vous** : l'auto-hébergement implique le déploiement, TLS, le durcissement,
  les sauvegardes, les mises à jour, le contrôle d'accès, ainsi que les obligations de protection
  des données pour tout ce que vous stockez. Le projet fournit une configuration par défaut
  raisonnable, pas un service géré.
- **Ce qu'il n'est pas** : ni offre SaaS hébergée, ni contrat de support commercial, ni accord de
  niveau de service, ni certification selon une norme, ni conseil juridique.
- **Qui le maintient** : une personne, en plus d'un emploi à temps plein. Les tickets (issues) et
  les discussions sont lus et traités, en général sous quelques jours.

## Pages de ce wiki

- **[Docker : utiliser l'image et les variables d'environnement](Docker-fr)** — comment exécuter
  l'image GHCR publiée, les configurations JSON ou PostgreSQL/MariaDB, toutes les variables
  d'environnement utiles, et pourquoi construire sa propre image est en général inutile
- **[Architecture et modules](Architecture-and-Modules-fr)** — structure du code et aperçu de
  chaque module
- **[FAQ](FAQ-fr)** — questions fréquentes
- **[Contribuer](Contributing-fr)** — comment contribuer au projet
- **[Aperçu : nouveautés de la version 1.85 (bêta)](Preview-1.85-Beta-fr)** — fonctions en
  développement bêta, pas encore publiées
- **[Nouveautés de la version 1.84](Preview-1.84-Beta-fr)** — publiée le 15 novembre 2026

## Projets associés

- **[NIS2 Quick-Check](https://github.com/coolstartnow/nis2-quickcheck)** — autodiagnostic NIS2 gratuit (10 domaines × 5 questions,
  les 27 États membres, les 24 langues officielles de l’UE), entièrement dans le navigateur.
- **[CRA-Check](https://coolstartnow.github.io/CRA-Check/?lang=fr)** ([code source](https://github.com/coolstartnow/CRA-Check)) —
  première évaluation gratuite au titre du **Cyber Resilience Act** (règlement (UE) 2024/2847) : jusqu’à 11 questions sur le champ
  d’application, les exemptions, le rôle et la classe de produit, avec la procédure d’évaluation de la conformité, les obligations
  par rôle et les échéances. Un seul fichier HTML, utilisable hors ligne, sans suivi, dans les 24 langues officielles de l’UE.
  Pas un conseil juridique.

Les deux sont autonomes, ne font pas partie d’ISMS Builder et ne sont pas nécessaires pour l’utiliser.

## Liens externes importants

- [README](https://github.com/coolstartnow/isms-builder#readme) — démarrage rapide, liste complète
  des fonctions, captures d'écran
- [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) — documentation détaillée
  des modules (DE/EN/FR/NL/HU/ET), référence d'architecture, spécification OpenAPI
- [CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md)
- [Feuille de route](https://github.com/coolstartnow/isms-builder#roadmap)

---
© 2026 Claude Hecker
