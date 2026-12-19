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

- **19/12/2026 — v134** : les huit épilogues de fin traduites (les variantes de spoiler comprises), corrections d'harmonisation de fin de partie (ligne de ley, évacuation du virus, vouvoiement de Lofwyr) et création du pipeline de relecture qualité convo par convo.
- **19/12/2026 — v133** : finale d'Apex Rising et manoir Harfeld : passes qualité des dialogues Monika et Vauclair, écrans de chargement complétés (variantes de spoiler comprises), interacteurs et objectifs des 6 cartes du final.
- **18/12/2026 — v132** : sortie Blitz relue en jeu, 12 écrans de fin traduits, harmonisation hacker/contourner, hub complet (café, boutiques, portes), « Faire le ménage » couverte, correctifs de chargement.
- **16/12/2026 — v131** : mission de confiance de Blitz (braquage : interacteurs, écran de fin, compteur HUD « Bits de contrôle ») ; harmonisation matrice au canon SR6 (CI Cerbère, CI Guetteur) ; relectures (vouvoiements Glory/Blitz, faux amis, marchand de talismans) ; écran de fin de Glory (3 variantes).
- **15/12/2026 — v129** : plugin v1.0.1 (karma disponible affiché, « Équipé » au magasin) ; **mission de confiance d'Eiger** (1 carte + debrief au hub) : interrogation de l'Ingénieur relue, debrief traduit, écran de chargement (synopsis + retour au Kreuzbasar), interacteurs (chariot, drone coursier, barils, caisses).
- **14/12/2026 — v128** : harmonisations canon (boîte aux lettres morte, tireur d'élite, recharge, perce-blindage, chaman) ; **dialogue Bannik/Dr X au Weinkeller** (passe de style complète) ; écrans d'avancement (boutons et rôles).
- **13/12/2026 — v127** : l'ensemble des catalogues de traduction (campagne,
  Berlin, DMS, Seattle) est réintroduit et consolidé dans le plugin ;
  refonte complète et validée de bout en bout de l'overlay (v1.0.0) ;
  Berlin est livré avec son `.mo` harmonisé et trié.
- **13/12/2026 — v126** : BepInEx 5.4.23, 29 corrections PO au canon SR6,
  table 2220 → 979 (1 241 doublons PO retirés), écrans de progression
  d'équipage restitués.
- **13/12/2026 — v125** : nouvelle architecture 100 % additive — injecteur
  runtime 0.9.3, interface du moteur couverte, correctif du bug de
  lancement de campagne, fichier `.reg` d'installation.
- **12/12/2026 — v123+v124** : raid Aztechnology complet, mission OTK
  intégrale, expressions idiomatiques revues.
- **12/12/2026 — v122** : correctif interacteur U-Bahn du labo abandonné
  (retour Kreuzbasar) : le libellé « Monter dans le train » avait disparu
  au survol ; cause racine trouvée après bisection complète.
- **11/12/2026 — v108 à v120** : les missions secondaires passées au fichier par fichier :
  - **raid Aztlan** (Aztechnology) : 3 cartes traduites de bout en bout, écrans de chargement, objectifs, popups et barks patchés directement dans les fichiers du moteur ;
  - **AG Chemie** (3 cartes), **égouts** et **pharmacie** (compléments + sous-sol de confinement) : interacteurs étiquetés, jackpoints et écrans de chargement ;
  - **labo abandonné** (mission d'Ezkibel) : corruption ancienne du pack réparée, 81 interactions toutes étiquetées (plus aucun libellé anglais au survol), écran de fin absent du PO traduit à la main ;
  - **PO v108 à v120** : espaces insécables appliqués partout (4 384 chaînes), standardisation « keycard » → « carte d'accès », terminologie des panneaux (lecteur / console / boîtier de commande), « aile des managers », « Carte de direction », harmonisations tu/vous (Kami, Philip Rex) et coquilles des sessions de test.
- **10/12/2026 — v99 à v107** : journée complète sur la campagne :
  - **grand passage au crible du PO** : 50 corrections (Feuerschwinge partout, « Tueur de dragons » canon SR6, « Nuits de la Rage », marchand de talismans, smartlink, répliques et blocs restés en anglais, jetons et accords), 0 bloquant au crible automatique ;
  - **mission du Policlub Humanis** de bout en bout (interacteurs, survols, écran de chargement, relecture du climax) et **carte « En transit »** complète (fusibles, popup d'embuscade, plus aucun libellé anglais au survol) ;
  - **mission « Des temps difficiles » (Gesundbrunnen)** : 23 interacteurs étiquetés, dont le correctif « Cage d'escalier » (le nom interne du prop était trompeur) ;
  - **manifeste du pack réparé** (1355 tailles d'entrées resynchronisées) ;
  - coquilles relevées en relecture (briefing de Frau Müller, « Pousse-toi », Samuel Beckenbauer, réplique trid de Blitz).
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
