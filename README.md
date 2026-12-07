# Shadowrun: Dragonfall — Traduction française

## Description de la traduction

Traduction française complète de *Shadowrun: Dragonfall – Director's Cut* : la campagne (18 566 entrées, 100 % traduites) et le pack de contenu `berlin` (1 073 entrées : objets, sorts, capacités, libellés d'interface).

S'y ajoutent quelques fichiers de jeu directement patchés, impossibles à traduire via les catalogues : les étiquettes d'interacteurs des cartes (« Se brancher », « Pirater le nœud », « Sortir »…) et l'écran de chargement d'arrivée au Kreuzbasar.

`GLOSSAIRE.md` documente les choix de traduction terme par terme. Les `.mo` sont les fichiers lus par le jeu ; les `.po` sont les sources, à ouvrir dans Poedit pour relire ou modifier la traduction.

## Installation

Le dépôt reflète directement l'arborescence du jeu : chaque fichier se trouve à l'emplacement exact où il doit vivre dans votre installation.

1. Téléchargez le dépôt (bouton *Code* → *Download ZIP*).
2. Copiez le dossier `Dragonfall_Data\` du dépôt vers votre dossier `Shadowrun Dragonfall Director's Cut\` (fusion des arborescences, remplacez les fichiers quand Windows le demande).

C'est tout : la campagne, le pack berlin et les fichiers patchés s'installent en une seule copie. Si vous préférez compiler vous-même les `.mo` depuis les `.po` (Poedit, ou `msgfmt`), remplacez-les aux mêmes emplacements.

Quelques remarques :

- sauvegardez vos fichiers d'origine avant remplacement si vous voulez pouvoir revenir en arrière ; après un « Vérifier l'intégrité des fichiers » Steam, les fichiers du dépôt sont rétablis en anglais, il suffit de les recopier ;
- les écrans de chargement du hub sont figés dans les sauvegardes au moment où ils s'affichent : une sauvegarde antérieure à l'installation peut encore afficher un écran anglais ; rejouez la scène concernée puis sauvegardez pour la figer en français.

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
- écran de chargement d'arrivée au Kreuzbasar traduit directement dans le fichier de scène
- étiquettes d'interacteurs des cartes traduites et complétées : « Se brancher », « Se déconnecter », « Pirater le nœud », « Sortir », « Bouche d'aération », « Ouvrir », « Inspecter », « Prendre », « Utiliser »
- le dépôt reflète désormais directement l'arborescence du jeu : installation en une seule copie du dossier `Dragonfall_Data\`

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
