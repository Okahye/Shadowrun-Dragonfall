# Shadowrun: Dragonfall - Director's Cut — Traduction française

Traduction française complète de la campagne **Shadowrun: Dragonfall -
Director's Cut**, avec un injecteur runtime qui couvre aussi les textes du
moteur que la localisation officielle ne sert pas (libellés d'interface,
tooltips de capacités et de sorts, écrans de chargement, noms d'objets).
**Aucun fichier du jeu n'est modifié** : tout est additif, le pack reste
vanille et vos sauvegardes sont intactes.

## Contenu

- **La campagne intégrale en français** (dialogues, narration, objectifs,
  descriptions) via les fichiers de localisation `.po` / `.mo`
- **Un injecteur de traduction** (plugin BepInEx) qui traduit à l'affichage
  les textes du moteur restés en anglais : labels d'interface, tooltips
  (sorts, programmes de deck, capacités), écrans de chargement, libellés
  de cartes, noms d'objets

## Installation (3 gestes)

Prérequis : une installation propre du jeu (Steam, GOG ou Epic).

1. Téléchargez l'archive du dépôt (bouton **Code → Download ZIP**)
2. Extrayez son contenu dans le dossier du jeu (fusionnez avec les
   dossiers existants — `BepInEx/` et `Dragonfall_Data/` s'imbriquent)
3. Double-cliquez sur **`Passer_le_jeu_en_francais.reg`** et acceptez
   la fusion dans le registre
4. Lancez le jeu : c'est en français, du menu principal jusqu'aux
   dialogues, y compris au tout premier lancement d'une campagne

Aucune autre dépendance : BepInEx 5.4.23.6 est inclus, préconfiguré.

> Si le fichier `.reg` est refusé, lancez le jeu une fois (il crée sa
> clé au registre), fermez-le, puis double-cliquez à nouveau.

## Désinstallation

Supprimez le dossier `BepInEx/`, les fichiers `winhttp.dll`,
`doorstop_config.ini` et `dinput8.dll` à la racine du jeu, ainsi que les
fichiers de localisation livrés dans
`Dragonfall_Data/StreamingAssets/ContentPacks/DragonfallExtended/data/loc/fr/`.

## Questions fréquentes

- **À la création d'une nouvelle campagne, le début s'affiche en
  anglais ?** Ce bug du moteur (la liste des fichiers de langue était
  mise en cache trop tôt) est **corrigé par le plugin depuis la
  v0.9.3** : le jeu se localise nativement dès le premier écran,
  y compris les dialogues d'une toute nouvelle campagne. Plus
  aucune manipulation n'est nécessaire.
- **Mes sauvegardes ?** Elles ne sont pas touchées : la traduction vit
  dans des fichiers séparés de vos sauvegardes.
- **Une voix off en français ?** Non incluse : cette traduction est
  indépendante de tout autre mod.

## Choix de traduction

Les arbitrages terminologiques (univers Shadowrun, Sixth World / SR6 en
tant que référence canonique française, registres des personnages) sont
documentés dans `GLOSSAIRE.md`.

## Remerciements

Nos remerciements vont avec une profonde marque de respect au collectif **Ombres portées**, traducteurs officiels de la gamme Shadowrun en français (Black Book Éditions) : leur immense travail sur la traduction de Shadowrun a guidé la nomenclature de ce mod, et cette traduction s'efforce d'être fidèle à leur œuvre à chaque doute.

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonnes runs dans les ombres.

## Journal des versions

- **v127** : l'ensemble des catalogues de traduction (campagne, Berlin,
  DMS, Seattle) est réintroduit et consolidé dans le plugin ; le script
  d'overlay est entièrement reformaté (v1.0.0) ; Berlin est livré avec
  son `.mo` harmonisé et trié.
- **v126** : lexique aligné sur le canon SR6 français (équipements, matrice,
  idiomes), harmonisation complète table/PO (1 241 doublons retirés),
  restauration des 38 écranments de progression d'équipage, BepInEx 5.4.23.6.
- **v125** : nouvelle architecture 100 % additive — injecteur runtime 0.9.3,
  interface du moteur couverte, correctif du bug de lancement de campagne,
  fichier `.reg` d'installation.
- **v124** : lot de session — le calque « C'est juste » rendu idiomatique
  (« Fair enough » et sept variantes voisines).
- **v122** : clôture totale du bug des interacteurs U-Bahn, confirmée en jeu.
- **v115** : corrections de dialogues — « à l'air » ×3, doubles « déjà »,
  accords au passage.
- **v114** : corrections de dialogues — « d'elfes à combattre »,
  accords du résumé de série.
- **v113** : corrections de dialogues — accords et coquilles de conversation.
- **v112** : corrections de dialogues — coquilles de conversation,
  insécables auditées.
- **v111** : corrections de dialogues — boîtiers colorés, « entendu
  parler », accords au passage.
- **v110** : ouverture de la porte de déploiement — première version
  publiée du corpus de dialogues corrigés.

## Crédits

- **Shadowrun: Dragonfall - Director's Cut** : Harebrained Schemes.
  Shadowrun est une marque de The Topps Company, Inc.
- Traduction française : projet de fans, indépendant de l'éditeur.
- Injecteur : plugin .NET basé sur BepInEx (MIT/LGPL) et Harmony.
