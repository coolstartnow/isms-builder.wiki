# Aperçu : nouveautés de la version 1.84 (bêta)

*🇩🇪 [Deutsch](Vorschau-1.84-Beta) · 🇬🇧 [English](Preview-1.84-Beta-en) · 🇫🇷 Français · 🇳🇱 [Nederlands](Preview-1.84-Beta-nl) · 🇭🇺 [Magyar](Preview-1.84-Beta-hu) · 🇪🇪 [Eesti](Preview-1.84-Beta-et)*

> **État : 2 novembre 2026 — version de développement `1.84.0-beta.35`. Pas encore publiée.**
> Cette page décrit des fonctions en développement bêta. Elles ne sont **ni dans l'image Docker
> publiée ni dans une version officielle**, et il n'y a **aucune date de publication**. Le
> périmètre, les noms et le comportement peuvent changer d'ici la publication. En production, la
> version publiée reste la référence (voir [Docker](Docker-en)).

Tous les textes et modèles sont des propositions à adapter — **pas un conseil juridique** et pas
des listes de contrôle officielles. Les textes techniques en français, néerlandais, hongrois et
estonien sont nos propres traductions ; une relecture par un professionnel est recommandée.

## Nouvelle langue : l'estonien (Eesti)

En plus de l'allemand, de l'anglais, du français, du néerlandais et du hongrois, l'**estonien**
est disponible comme sixième langue. Il est entièrement mis en œuvre dans la bêta :

- **Interface et messages du serveur :** tous les textes de l'interface (environ 2 700) et les
  tables de messages et de libellés du serveur.
- **Contenus :** modèles RGPD, modèles d'AIPD avec pré-vérification, modèles de continuité
  d'activité pour BIA, plans et exercices, les 149 titres du catalogue de brouillons par IA et le
  catalogue SoA/NIS2.
- **Documentation :** les guides utilisateur des modules existent en estonien
  (`docs/*.et.md`).
- **Démo :** un jeu de démonstration estonien propre, avec des scénarios nationaux plutôt qu'une
  simple traduction. Il en va de même pour le jeu hongrois.
- **Choix de la langue :** l'estonien apparaît sur la page de connexion et dans les sélecteurs de
  langue ; la langue du navigateur `et` le sélectionne automatiquement. Comme pour le français, le
  néerlandais et le hongrois : **traduction propre, non relue par des locuteurs natifs.**
- **Brouillons par IA :** la langue de la demande est celle de l'interface ou l'anglais.

## Auto-évaluation des fournisseurs

- **Modèles de questionnaire** (Fournisseurs → Modèles de questionnaire) : deux catalogues —
  « Standard » (19 questions) et « Contrôle NIS2 des fournisseurs » (56 questions en 13 sections,
  structurées selon la directive (UE) 2022/2555, art. 20, art. 21, par. 2, points a) à j), et
  art. 23 ; formulations propres, pas une liste de contrôle officielle). Les questions peuvent être
  adaptées par modèle et par fournisseur, marquées comme obligatoires et accompagnées d'une
  remarque. Le catalogue NIS2 existe en allemand et en anglais ; les autres langues affichent
  l'anglais pour l'instant.
- **Langue, interlocuteur, adresse :** lors de la création d'un lien, seules les langues activées
  dans les paramètres de l'organisation sont proposées. Chaque questionnaire a un interlocuteur
  (par défaut le RSSI) ; l'adresse de l'organisation se gère dans les paramètres de l'organisation.
- **Formulaire PDF à remplir :** le questionnaire peut être téléchargé sous forme de PDF
  remplissable (logo, adresse, interlocuteur, cases oui/non, champs de texte). Le jeton d'accès ne
  figure pas dans le PDF.
- **Saisie manuelle des réponses :** les réponses qui arrivent autrement (par ex. un formulaire
  rempli) peuvent être saisies à la main.
- **« Boîte aux lettres » séparée (facultatif) :** l'ISMS Builder interne n'a pas besoin d'être
  exposé à Internet. Un petit service distinct reçoit les réponses des fournisseurs et ne contient
  **aucune donnée du SMSI**. Le builder y dépose les questionnaires *en sortie* et en récupère les
  réponses *en sortie*. Le navigateur du fournisseur **chiffre les réponses avant l'envoi**
  (AES-256-GCM ; la clé est enveloppée avec RSA-OAEP-256 pour la clé publique du builder). La clé
  privée reste dans le builder ; la boîte aux lettres ne voit que du texte chiffré. Ce service est
  un projet distinct et **n'est pas encore publié**.

## PDF et impression

- **Police au choix** (Administration → Organisation) : Liberation Sans (par défaut), Noto Sans,
  DejaVu Sans, une **police personnelle** (téléversement) ou la police PDF standard Helvetica. Les
  polices fournies contiennent les lettres des 24 langues officielles de l'UE (vérifiées avec nos
  propres listes de lettres) : p. ex. le hongrois ő/ű, le polonais ł ou le texte bulgare et grec
  s'affichent correctement.
- S'applique à tous les PDF générés par le serveur (export de documents, attestation de
  participation, formulaire fournisseur) **et** aux vues d'impression des modules.
- Le **code et les références** (style machine à écrire) sont composés en *Nimbus Mono PS*. Avec
  Helvetica, Courier reste utilisé. Lors du téléversement d'une police personnelle, le serveur
  vérifie qu'elle autorise l'intégration dans les PDF.

## Continuité d'activité (BCM)

- **Registre des exigences ISO 22301 :** chapitres 4 à 10 sous forme d'arborescence avec statut,
  responsables, preuves et liens vers BIA, plans et exercices, plus une barre de couverture. **Le
  texte de la norme n'est pas fourni** — un administrateur l'importe depuis l'édition sous
  licence.
- **Modèles** pour les BIA (8), les plans (9, p. ex. cyberattaque/rançongiciel, urgence
  informatique, panne de courant, perte d'un site, défaillance d'un fournisseur, pandémie,
  communication de crise) et les exercices (6).
- **Brouillons par IA** pour les plans et les exercices via la boîte de dialogue sécurisée (voir
  ci-dessous).
- Nouvelle introduction à l'ISO 22301 dans le guide du module (avec nos propres mots, sans texte
  de la norme).

## Protection des données (RGPD)

- **AIPD :** neuf modèles pour des traitements typiques (p. ex. vidéosurveillance, profilage,
  données de santé, contrôle d'accès biométrique, dispositif d'alerte, recrutement), une
  pré-vérification « une AIPD est-elle nécessaire ? », une étape de relecture avec l'avis du
  délégué à la protection des données avant l'approbation, et une vue d'impression.
- **Modèles** pour le registre des traitements (14), les contrats de sous-traitance (12), les
  violations de données (10), les droits des personnes concernées (10) et les MTO (24) en six
  langues (DE, EN, FR, NL, HU, ET). Un modèle ne fait que pré-remplir le formulaire ; rien n'est
  créé tant que vous n'enregistrez pas.

## Documents et brouillons par IA

- **Export CSV** de tous les documents et **import CSV** avec aperçu. L'import ne crée que de
  nouveaux brouillons et ne modifie jamais les documents existants.
- **Remplir les espaces réservés** aussi dans le texte collé (`{{COMPANY_NAME}}`,
  `{{ISMS_OWNER}}`, … repris de Administration → Organisation).
- **Brouillons par IA (assistant de politiques) :** deux voies dans la même boîte de dialogue —
  via l'IA locale connectée (Ollama) ou par « Copier le texte » vers une IA de votre choix. Un
  filtre bloque les données personnelles ; la liste de titres compte 149 entrées.

## Formation

- **Pièces jointes** aux fiches de formation (PDF, PNG, JPG, DOCX, XLSX, TXT jusqu'à 20 Mo ;
  l'extension et l'en-tête du fichier sont vérifiés) et **attestation de participation en PDF**.

## Démo

- Deux comptes de démonstration supplémentaires pour séparer le RSSI du délégué à la protection
  des données (tous deux sans droits d'administrateur) ; voir le guide de la démo dans le manuel
  du système.

## Retours

Les erreurs et les souhaits sont les bienvenus via les
[Issues](https://github.com/coolstartnow/isms-builder/issues) ou les
[Discussions](https://github.com/coolstartnow/isms-builder/discussions).

---
© 2026 Claude Hecker
