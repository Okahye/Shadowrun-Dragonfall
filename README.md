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

## Changelog

- **17/12/2026 — v132** : relecture en jeu de la sortie Blitz et du retour au Kreuzbasar (dialogue du coffre, contre-sens et tutoiements corrigés) ; les douze écrans de fin de mission manquants traduits ; « hacker » au lieu de « contourner » partout ; passe complète du hub (café, boutiques, plaques Knight Errant, portes, cyberwares du marchand) ; « Faire le ménage » couverte ; correctifs de chargement (clés `\n\n`).
- **16/12/2026 — v131** : mission de confiance de Blitz (braquage : interacteurs, écran de fin, compteur de dettes), harmonisation CI canon SR6, HUD matrice, relectures.
- **15/12/2026 — v129** : plugin v1.0.1 (karma disponible affiché, « Équipé » au magasin) ; mission de confiance d'Eiger complète.
- **14/12/2026 — v128** : harmonisations canon (boîte aux lettres morte, tireur d'élite, recharge, perce-oreille), correctifs du plugin, relectures.
- **13/12/2026 — v127** : catalogues de traduction (campagne, Berlin, DMS, Seattle) consolidés dans le plugin ; refonte validée de l'overlay (v1.0.0) ; `.mo` Berlin harmonisé.
- **13/12/2026 — v126** : BepInEx 5.4.23, 29 corrections PO canon SR6, table allégée (2220 → 979 entrées), écrans de progression d'équipage restitués.
- **13/12/2026 — v125** : nouvelle architecture 100 % additive (injecteur 0.9.3, interface du moteur couverte, correctif lancement campagne, `.reg` d'installation).
- **12/12/2026 — v123+v124** : raid Aztechnology complet, mission OTK intégrale, expressions idiomatiques revues.
- **12/12/2026 — v122** : correctif interacteur U-Bahn du labo abandonné (« Monter dans le train » disparu au survol, cause racine par bisection).
- **11/12/2026 — v108 à v120** : missions secondaires de bout en bout (raid Aztlan, AG Chemie, égouts, pharmacie, labo abandonné : 81 interactions), insécables PO (4 384 chaînes), standardisation « keycard ».
- **10/12/2026 — v99 à v107** : campagne : 50 corrections au crible du PO, Humanis et Gesundbrunnen complets, manifeste du pack réparé (1 355 tailles), coquilles de relecture.
- **10/12/2026 — v95** : correctif matrice de la pharmacie (« Se débrancher ») et coquilles de relecture.
- **09/12/2026 — v94** : mission de la pharmacie (interacteurs, écran de fin, renforts Knight Errant), écrans de chargement.
- **08/12/2026 — v89** : relecture complète de l'hôtel Das Kesselhaus (205 coquilles), écran de chargement.
- **07/12/2026 — v84** : coquilles en jeu et libellés d'interacteurs (Kreuzbasar, labo abandonné, missions).
- **07/12/2026 — v83** : finitions de relecture ; le dépôt reflète l'arborescence du jeu.
- **06/12/2026 — v81** : grande passe de relecture en jeu (207 répliques : grammaire, tu/vous, calques).
- **05/12/2026 — v74** : coquilles en jeu et terminologie SR6 (ork, Matrice, fixer…).
- **05/12/2026 — v72** : harmonisation tutoiement/vouvoiement, typographie, jetons et chaînes réparés.
- **03/12/2026 — v63** : pack `berlin` traduit (1 073 entrées), publication du glossaire.
- **30/11/2026 — v1** : refonte complète de la traduction : les 18 566 entrées relues une à une, terminologie SR6.
- **10/12/2026 — v95** : correctif matrice de la pharmacie (« Se débrancher ») et coquille de Samuel Beckenbauer.
- **09/12/2026 — v94** : mission de la pharmacie (interacteurs, écran de fin, renforts Knight Errant), écrans d'avancement des compagnons, popups de tutoriel du hub.
- **08/12/2026 — v89** : relecture complète de l'hôtel Das Kesselhaus : 205 coquilles corrigées, écran de chargement traduit, 54 libellés d'interacteurs ajoutés.
- **07/12/2026 — v84** : coquilles relevées en jeu et libellés d'interacteurs (Kreuzbasar, labo abandonné, mission d'Eiger).
- **07/12/2026 — v83** : finitions de relecture en jeu ; le dépôt reflète l'arborescence du jeu (installation en une copie).
- **06/12/2026 — v81** : grande passe de relecture en jeu (207 répliques) : grammaire, tu/vous, calques, codes de saisie, terminologie SR6.
- **05/12/2026 — v74** : coquilles en jeu et terminologie SR6 (ork, Matrice, fixer…).
- **05/12/2026 — v72** : harmonisation tutoiement/vouvoiement, typographie, jetons et chaînes réparés.
- **03/12/2026 — v63** : pack `berlin` traduit (1 073 entrées), publication du glossaire.
- **30/11/2026 — v1** : refonte complète de la traduction : les 18 566 entrées relues une à une, terminologie arbitrée d'après les sources officielles.
