# Shadowrun: Dragonfall — Traduction française

## Description de la traduction

Traduction française complète de *Shadowrun: Dragonfall – Director's Cut* : 18 566 entrées de campagne, 100 % traduites, plus le pack de contenu `berlin` (1 073 entrées : objets, sorts, capacités, libellés d'interface).

Le dépôt contient :

| Fichier | Contenu | Utilisation |
|---|---|---|
| `game/Dragonfall_Data/StreamingAssets/ContentPacks/DragonfallExtended/data/loc/fr/DragonfallExtended.po` / `.mo` | Campagne Dragonfall Director's Cut (18 566 entrées) | Le `.mo` est le fichier utilisé par le jeu |
| `berlin.po` / `berlin.mo` | Pack de contenu `berlin` (1 073 entrées) | Le `.mo` est le fichier utilisé par le jeu |
| `game/Dragonfall_Data/StreamingAssets/ContentPacks/DragonfallExtended/data/maps/` et `.../data/scenes/` | Fichiers de jeu patchés : étiquettes d'interacteurs des cartes, écran de chargement du Kreuzbasar | À copier tels quels dans le dossier du jeu |
| `GLOSSAIRE.md` | Choix de traduction terme par terme | Documentation |
| `METHODOLOGIE_PATCHS.md`, `INSTALL.md`, `docs/`, `tools/` | Documentation complète de la chaîne de traduction et scripts | Outillage |

Les `.mo` sont déjà compilés et prêts à l'emploi. Les `.po` sont les sources : à ouvrir dans Poedit si vous voulez relire ou modifier la traduction.

## Installation

Le plus simple est de télécharger le dépôt (bouton *Code* → *Download ZIP*) et de copier le contenu du dossier `game\` vers `Shadowrun Dragonfall Director's Cut\`, en fusionnant les arborescences (tout est détaillé dans `INSTALL.md`, sauvegarde des fichiers d'origine incluse) :

1. `game\Dragonfall_Data\StreamingAssets\ContentPacks\DragonfallExtended\data\` : traduction de la campagne (`loc\fr\DragonfallExtended.mo` et sa source `.po`), cartes et scène patchées (`maps\`, `scenes\`)
2. `berlin.mo` : à copier dans `ContentPacks\berlin\data\loc\fr\` (créez l'arborescence si besoin)

Si vous préférez compiler vous-même les `.mo` à partir des sources `.po` (avec Poedit, ou `python3 tools/compile_mo.py DragonfallExtended.po DragonfallExtended.mo`), remplacez le `.mo` correspondant au même endroit.

### Passer le jeu en français

1. Installez le jeu et lancez-le une première fois (pour initialiser les clés dans l'éditeur de registre)
2. Ouvrez `Regedit.exe`
3. Allez dans `HKEY_CURRENT_USER\Software\Harebrained Schemes\Dragonfall`
4. Double-cliquez sur `Settings.Language_h2828946908`
5. Changez la valeur `"NONE"` en `"FR"`
6. Fermez regedit et lancez le jeu

Les menus devraient alors s'afficher en français. Attention : quand vous créez une nouvelle campagne, l'écran de chargement et les dialogues restent en anglais (le jeu ne charge pas la traduction au démarrage d'une nouvelle campagne). Revenez au menu principal, puis chargez la partie sauvegardée automatiquement : le jeu passera en français.

## Changelog

### 07/12/2026 — v82-v83 : finitions de relecture, écran du Kreuzbasar et interacteurs des cartes

- passe de finitions relevées en jeu : intitulés des salaires des équipiers, « credstick » harmonisé en « créditube » partout (55 occurrences), tutoiement de Blitz harmonisé, formulations raides débloquées
- relecture complète de l'introduction et du manoir Harfeld ; « Opérations matricielles » et « Hacker la porte de X » alignés sur le glossaire
- écran de chargement d'arrivée au Kreuzbasar traduit directement dans le fichier de scène (patch « iso-longueur », méthode documentée dans `METHODOLOGIE_PATCHS.md`)
- étiquettes d'interacteurs des cartes traduites et complétées : « Se brancher », « Se déconnecter », « Pirater le nœud », « Sortir », « Bouche d'aération », « Ouvrir », « Inspecter », « Prendre », « Utiliser »
- nouvelle arborescence installable : le dépôt reflète l'arborescence du jeu dans `game/` (copier tel quel), avec documentation complète (`METHODOLOGIE_PATCHS.md`, `INSTALL.md`, `docs/`) et scripts de la chaîne (`tools/`)

### 06/12/2026 — v75-v81 : passe de relecture en jeu (207 répliques revues)

Relecture de la campagne à partir de captures d'écran en jeu, sources anglaises intactes :

- grammaire et orthographe : participes passés, impératifs (« rappelle-toi », « dis-lui »), accords, ponctuation, et registres tu/vous mélangés dans une même réplique harmonisés
- Dietrich : dialogue du run Humanis réécrit dans sa voix ; les « boss » restés en anglais (16 occurrences) harmonisés en « patron », Blitz restant « chef »
- calques et contresens corrigés : « bâti comme une borne d'incendie » (fireplug), « de la mauvaise graine » (bad news), « changer d'avis » (change his mind), « tu m'as bien eu » (screwed me over), « Harrow, ça sent le roussi »
- tournures trop littéraires débloquées chez Amsel, Maliit, Schrotty, Eiger et le gardien nain de la porte du Kiez
- écran de chargement du complexe Humanis : « False Flag » devient « Fausse bannière » (titre de scène et objet), synopsis réécrit (« Vous entrez dans le complexe... »)
- codes de saisie des claviers en jeu : la logique de la scène compare la saisie au mot anglais stocké dans le scénario, les indices, emails et cartes affichent donc désormais le code réel à taper (« Pride », « Purity », « Humanis Forever », « Project Atlas »)
- terminologie alignée sur la gamme officielle SR6 VF : « Policlub Humanis », « Tueur de dragons » pour l'esprit mentor, Kreuzbasar au masculin ; bio de Dietrich harmonisée (punk-rocker, chaman)

### 05/12/2026 — v73/v74 : coquilles et terminologie SR6

Injection groupée des coquilles relevées en jeu : reformulations de répliques (Blitz face au coffre, cuisinier de la planque) et terminologie alignée sur la gamme officielle SR6 VF (Ombres portées, Black Book Éditions) : backdoor et fixer conservés en VO, ork, runneuse, métahumaine, Matrice à la majuscule, « Code mystérieux » pour le coffre de l'hôtel. Arbitrage appuyé sur le corpus de référence SR6 VF du projet (21 livres, texte intégral extrait et vérifié). Passe suivante en v74, le même jour : tutoiement de Blitz avec le joueur (rencontre et recrutement au Kesselhaus, sept répliques) et reformulations de répliques trop littérales (« Au pire, je peux toujours servir de chair à canon pendant que quelqu'un se remet sur pied », « Notre collaboration s'arrête là »).

### 05/12/2026 — v72 : harmonisation des pronoms et finitions

Harmonisation du tutoiement/vouvoiement à la suite d'un audit complet des dialogues : coéquipiers, Silke (tutoiement dans les moments intimes), Feuerschwinge, Marta et Glory. Suppression des espaces parasites en début de paragraphe (108 corrections), ponctuation nettoyée (86 lignes de points multiples), jetons du moteur réparés (23 corrections de casse), chaînes de traduction cassées consolidées (61), dédoublonnage de répliques et corrections de coquilles relevées en jeu.

### 03/12/2026 — v63 : pack Berlin, glossaire et correctifs

Traduction du pack de contenu `berlin` (1 073 entrées) : les objets et capacités utilisés par la campagne (sorts, fétiches d'invocation, drones, implants, armes) s'affichaient auparavant en anglais. Il s'installe dans son propre dossier `loc\fr`, indépendamment de la campagne.

Correctifs de la campagne (35 entrées) : harmonisation des chiffres et statuts avec les textes anglais sources (Saignement, En feu, fétiches Feu et Terre), libellés d'armes et d'équipement (Enfield, Renraku, katana forgée main), et corrections de formulations relevées lors des tests en jeu.

Publication du glossaire : le fichier `GLOSSAIRE.md` documente les choix de traduction terme par terme (terminologie officielle, argot conservé en VO, noms propres allemands, etc.).

### 30/11/2026 — refonte complète de la traduction

Cette version remplace intégralement l'ancienne traduction de `DragonfallExtended.po`, qui reposait pour une large part sur des traductions automatiques (Google Translate, 2020) : phrases calquées sur l'anglais, fautes d'accord, formulations gauches, incohérences de registre entre les personnages.

Les 18 566 entrées ont été relues et corrigées une par une, avec l'anglais sous les yeux à chaque fois. La traduction assistée par IA (Mistral) a servi d'outil de proposition et de relecture ; chaque proposition a été validée ou corrigée manuellement. Chaque version a été jouée et vérifiée à l'écran, et les retours de test ont alimenté la version suivante, jusqu'à cette publication.

Harmonisation : vouvoiement du joueur envers les PNJ, tutoiement entre coéquipiers, argot des rues de Berlin là où il se doit. Eiger reste sèche, Blitz reste un decker bavasseur, Dietrich garde son cœur de barde. 79 entrées dupliquées ont été réparées, plus d'une centaine de passages raides reformulés, et les fautes d'accord et de frappe restantes corrigées.

Le vocabulaire a été arbitré terme par terme à partir de quatre sources croisées : les livres de règles officiels français (SR5/SR6), la traduction officielle de Shadowrun Returns (décompilée et comparée entrée par entrée), le glossaire légué par l'ancienne équipe de traduction (2015), et un méta-glossaire d'arbitrage construit pendant le travail (voir `GLOSSAIRE.md`). Quelques règles retenues : APEX reste sans article, IC reste en VO comme dans les livres de règles, l'argot des ombres reste en VO (chummer, drek, geek, soykaf), les termes techniques restent en VO (deck, decker, credstick, rigger), l'allemand de Berlin est respecté (Kreuzbasar, Feuerstelle, kiez), et les noms propres comme Knight Errant ne sont pas traduits.

## Remerciements et suite

Nos remerciements vont avec une profonde marque de respect au collectif **Ombres portées**, traducteurs officiels de la gamme Shadowrun en français (Black Book Éditions) : leur immense travail sur la traduction de Shadowrun a guidé la nomenclature de ce mod, et cette traduction s'efforce d'être fidèle à leur œuvre à chaque doute.

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Le fichier continue d'être amélioré : les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonnes runs dans les ombres.
