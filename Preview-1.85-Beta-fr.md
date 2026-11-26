# Aperçu : nouveautés de la version 1.85 (bêta)

*🇩🇪 [Deutsch](Vorschau-1.85-Beta) · 🇬🇧 [English](Preview-1.85-Beta-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](Preview-1.85-Beta-nl) · 🇭🇺 [Magyar](Preview-1.85-Beta-hu) · 🇪🇪 [Eesti](Preview-1.85-Beta-et)*

> **État : 26 novembre 2026 — version de développement `1.85.0-beta.13`. Pas encore publiée.**
> Cette page décrit des fonctions en développement bêta. Elles ne sont **ni dans l'image Docker
> publiée ni dans une version officielle**, et il n'y a **aucune date de publication**. Le
> périmètre, les noms et le comportement peuvent changer d'ici la publication. En production, la
> version publiée fait référence (voir [Docker](Docker-fr)).

Avec la 1.85, ISMS Builder passe d'un outil SMSI à une **plateforme GRC** (gouvernance, risques et
conformité) : il se connecte aux systèmes qui l'entourent, tient un journal d'audit qui détecte les
manipulations et fournit de nouveaux catalogues de mesures avec des renvois entre référentiels.

## Connexion : authentification unique et LDAP / Active Directory

- **OpenID Connect** (Microsoft Entra ID, Keycloak, Authentik, Okta, Dex, etc.) : Authorization
  Code Flow avec PKCE, state et nonce. Les comptes sont créés à la première connexion ; le rôle et
  les fonctions (RSSI, DPO…) proviennent des groupes et sont mis à jour à chaque connexion.
  Déconnexion facultative auprès du fournisseur d'identité.
- **LDAP / Active Directory** sur la page de connexion habituelle. TLS obligatoire (ldaps:// ou
  StartTLS, vérification du certificat toujours active, CA propre possible). Les mots de passe ne
  sont jamais enregistrés.
- Les comptes locaux ne sont jamais repris. « Masquer la connexion locale » n'est possible
  qu'après un test réussi de la source ; un outil en ligne de commande sert en cas d'urgence.

## Automatisation : jetons d'API et webhooks

- **Jetons d'API** pour n8n, Make, Node-RED ou vos scripts : droits par module, date d'expiration
  obligatoire (un an au plus), liste d'adresses IP facultative, révocation, limitation de débit.
  L'administration, les utilisateurs, les paramètres, l'export, SSO/LDAP et la 2FA ne sont jamais
  accessibles avec un jeton.
- **Webhooks** pour les incidents, mesures, risques, documents approuvés, constats,
  auto-évaluations des fournisseurs et erreurs NetBox : aucune donnée personnelle dans la charge
  utile, signature HMAC avec horodatage, nouvelles tentatives, journal de livraison. Les cibles sur
  localhost, les adresses link-local et les métadonnées cloud sont bloquées.
- Exemple pratique dans le guide : première évaluation des nouveaux incidents de protection des
  données avec n8n et une IA **exploitée en local**.

## Intégrations

- **NetBox** (lecture seule) : les équipements et, en option, les machines virtuelles deviennent
  des actifs. Les évaluations du SMSI ne sont jamais écrasées ; les objets absents de NetBox sont
  signalés, jamais supprimés.
- **Interface d'IA au choix :** Ollama ou un serveur compatible OpenAI (llama.cpp, LM Studio, vLLM,
  LocalAI, Open WebUI…), avec test de connexion.
- Toutes les intégrations se trouvent sous **Administration → Intégrations**, dans des
  sous-onglets dont l'ordre est réglable.

## Protection des preuves (journal d'audit détectant les manipulations)

- Une action d'administration délibérée et irréversible. Ensuite, chaque entrée d'audit rejoint
  une **chaîne HMAC-SHA256** à segments scellés ; la destruction de preuves (vider le journal,
  réinitialisation de la démo, suppression définitive) est bloquée.
- Vérification dans l'interface, à chaque démarrage et sans connexion en ligne de commande. Les
  constats sont affichés avec leur emplacement ; une copie de preuve est créée automatiquement.
- Avec MariaDB ou PostgreSQL, on peut retirer à l'application le droit de modifier la chaîne ; les
  commandes du guide ont été testées en laboratoire.
- Elle **détecte** les modifications, elle ne les empêche pas. Ce n'est ni une certification ni un
  conseil juridique.

## Plus de référentiels, avec renvois

Tous les catalogues fournis sont **désactivés par défaut** et s'activent par installation.

| Catalogue | Contenu | Source / licence |
|---|---|---|
| NIST CSF 2.0 | 106 sous-catégories, exemples de mise en œuvre, références informatives du NIST ; **renvois vers l'annexe A d'ISO/IEC 27001:2022 dans les deux sens** | NIST CSWP 29, republié avec l'accord du NIST |
| HIPAA Security Rule | 45 CFR §§ 164.308–164.316 : 22 normes, 43 spécifications de mise en œuvre (Required/Addressable) | réglementation fédérale américaine |
| Australie ISM / Essential Eight | 1 066 mesures (profil OFFICIAL) / 126 mesures (niveaux de maturité 1 à 3) | ASD, CC BY 4.0 |
| Règlement d'exécution NIS2 (UE) 2024/2690 | 53 exigences dans les versions officielles de/en/fr/nl/hu/et | EUR-Lex |
| Hongrie MK rendelet 7/2024 | 572 groupes d'exigences par classe de sécurité | texte officiel hongrois ; titres courts anglais traduits par nos soins |

La source, la version, la licence et l'attribution figurent pour chaque catalogue. Les textes ISO
ne sont toujours jamais fournis ; vous importez votre édition sous licence.

## Autres nouveautés

- Avis sur la page de connexion concernant les nouvelles fonctions à configurer par les
  administrateurs.
- Actifs dans la corbeille, filtre par origine ; l'import de scanner s'appelle désormais
  « Greenbone/OpenVAS ».
- Nouveaux guides en six langues : SSO et LDAP, jetons d'API et webhooks, protection des preuves,
  mesures de la DdA et formats de fichiers, dépannage de la connexion et des intégrations.

## Bon à savoir avant la mise à jour (à la sortie de la 1.85)

- Les modifications de la base de données sont appliquées automatiquement et uniquement par ajout.
- Sauvegardez le **répertoire de données** aussi avec SQLite, MariaDB ou PostgreSQL : jetons d'API,
  webhooks, logo, comptes de synchronisation et sessions y sont toujours stockés.
- `OLLAMA_HOST`, `OLLAMA_PORT` et `OLLAMA_MODEL` ne sont plus lus ; configurez l'IA sous
  Intégrations → IA ou utilisez `OLLAMA_URL`.
- La mise à jour n'active pas la protection des preuves.

Tous les détails : [CHANGELOG](https://github.com/coolstartnow/isms-builder/blob/main/CHANGELOG.md)
(après la publication) et les guides des modules dans [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

Les textes en français sont notre propre traduction ; une relecture professionnelle est recommandée.

---
© 2026 Claude Hecker
