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

- **16/12/2026 — v131** : **mission de Blitz** (le braquage) : passe complète (15+ interacteurs, écran de fin, compteur « Bits de contrôle », altercation relue) ; **harmonisation matrice** au canon SR6 (**CI Cerbère**, **CI Guetteur**, CI Éclair, CI Sentinelle) ; relectures (vouvoiements Glory/Blitz, faux amis, marchand de talismans, écran de fin de Glory en 3 variantes).
- **15/12 — v129** : plugin v1.0.1 (karma affiché, « Équipé » au magasin) ; mission d'Eiger complète (interacteurs, debrief, écrans).
- **13-14/12 — v127/v128** : refonte de l'overlay (v1.0.0), correctif du bug de localisation au premier lancement ; catalogues consolidés, harmonisations canon (boîte aux lettres morte, chaman, perce-blindage), dialogue Bannik/Dr X relu.
- **12-13/12 — v125/v126** : nouvelle architecture 100 % additive (BepInEx, fichier `.reg`, 3 gestes d'installation), table dédoublonnée, écrans de progression d'équipage ; raid Aztechnology et mission OTK intégrales.
- **10-12/12 — v94/v108-v124** : les missions secondaires de bout en bout (Aztlan, AG Chemie, égouts, pharmacie, labo abandonné, Humanis, Gesundbrunnen, transit, hôtel Das Kesselhaus) ; insécables appliqués partout (4 384 chaînes), « carte d'accès » standardisé, 200+ coquilles corrigées.
- **05-08/12 — v63/v74/v84** : Berlin traduit (1 073 entrées), grandes passes de relecture (grammaire, tu/vous, terminologie SR6), premières étiquettes d'interacteurs.
- **30/11/2026 — v1** : refonte complète : les 18 566 entrées relues une à une, terminologie arbitrée d'après les sources officielles.
