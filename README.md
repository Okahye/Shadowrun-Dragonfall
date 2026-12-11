# Shadowrun: Dragonfall — Traduction française

## Description de la traduction

Traduction française complète de *Shadowrun: Dragonfall – Director's Cut* : la campagne (18 575 entrées, 100 % traduites) et le pack de contenu `berlin` (1 073 entrées : objets, sorts, capacités, libellés d'interface).

L'ancien fichier de traduction (`.po`/`.mo`) ne couvre pas tout ! Certains textes sont compilés en anglais directement dans les fichiers du moteur, et restaient affichés tels quels à l'écran — écrans de chargement, étiquettes des objets interactifs des cartes, codes de saisie. Cette version complète intègre le travail mené fichier par fichier pour les inclure :

- **patchs chirurgicaux dans les fichiers binaires du jeu** : des phrases compilées par le moteur ont été modifiées à l'octet près, sans casser les structures internes des fichiers. L'exemple le plus visible est l'écran de chargement du Kreuzbasar, le hub du jeu, d'autant plus délicat que son texte est modifié dynamiquement par le moteur ;
- **interacteurs des cartes** : « Se brancher », « Se déconnecter », « Pirater », « Sortir », « Ouvrir », « Inspecter », « Prendre »… Du texte a été ajouté au survol des objets génériques qui n'en affichaient pas ;
- **codes de saisie des claviers en jeu** : indices, emails et cartes montrent désormais le code réel à taper.

Les écrans de chargement restants suivront dans une prochaine version.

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

- **12/12/2026 — v124** : finitions du raid Aztechnology et de la mission OTK :
  - **interacteurs du raid Aztechnology** (3 cartes) : les portes de cellule du labo Bloodline affichaient le libellé moteur « Open Door » au survol ; passe complète des étiquettes manquantes (portes de cellule « Ouvrir », « Caméras de sécurité », « Commandes de porte sécurisée », « Feu », camionnette, projecteurs) ;
  - **mission OTK International** (plan d'Amsel) : carte jamais traitée, passée intégralement au français — 21 portes, serveurs (« Détruire le serveur », « Serveur détruit »), « Terminal de contrôle des drones », alarmes, bibliothèque, classeur, tableau blanc, blouse de laboratoire — et écran de fin du retour en U-Bahn traduit à la main (absent du fichier de traduction) ;
  - **PO v124** : le calque plat « C'est juste » (calque de « Fair enough » et variantes) remplacé par un rendu naturel selon le locuteur dans 7 dialogues (« Ouais, d'accord, tu as raison », « Je te l'accorde », « Soit »…) ;
  - **outillage** : l'outil de patching signale désormais les interactions actives sans libellé (classe exacte du risque « libellé moteur anglais »), ce qui a permis de traiter la mission OTK d'un seul geste.
- **12/12/2026 — v123** : correction de style dans le dialogue du Dr Ezkibel (labo abandonné) : à la remise des échantillons de bioware, « C'est juste ici » devient « Les voici » (calque de l'anglais « It's right here » écarté).
- **11/12/2026 (soir) — v122** : correctif de l'interacteur U-Bahn du labo abandonné et finitions :
  - **correctif interacteur U-Bahn** (retour Kreuzbasar) : le libellé « Monter dans le train » avait disparu au survol. Cause racine après bisection complète (vanilla → FR13 → srt) : les objectifs du fichier scène (`.srt`) sont des clés de liaison référencées par la carte (`.srm`) ; la traduction de l'objectif « Return to the Kreuzbasar » rompait le lien avec la prop de sortie. Correctif appliqué et validé en jeu ;
  - **« Bureaux de la Direction »** : le lecteur du niveau Direction du labo abandonné indique désormais sa destination ;
  - **harmonisation « autorisation B »** : la carte d'accès du labo abandonné, les écrans et les panneaux disent tous « carte d'autorisation B » / « ACCÈS AUTORISATION B UNIQUEMENT » (l'ancienne variante « habilitation » est écartée pour la clearance B) ;
  - **outillage** : l'outil de patching refuse désormais de traduire un objectif référencé par la carte (garde-fou GOAL DUPLIQUÉ), pour que ce bug ne puisse plus se reproduire.
- **11/12/2026 — v108 à v120** : les missions secondaires passées au fichier par fichier :
  - **raid Aztlan** (Aztechnology) : 3 cartes traduites de bout en bout, écrans de chargement, objectifs, popups et barks patchés directement dans les fichiers du moteur ;
  - **AG Chemie** (3 cartes), **égouts** et **pharmacie** (compléments + sous-sol de confinement) : interacteurs étiquetés, jackpoints et écrans de chargement ;
  - **labo abandonné** (mission d'Ezkibel) : corruption ancienne du pack réparée, 81 interactions toutes étiquetées (plus aucun libellé anglais au survol), écran de fin absent du PO traduit à la main ; le lecteur du niveau Direction affiche « Lecteur de la Direction » ;
  - **PO v108 à v121** : espaces insécables appliqués partout (4 384 chaînes), standardisation « keycard » → « carte d'accès », terminologie des panneaux (lecteur / console / boîtier de commande), « aile des managers », « Carte d'accès de la Direction », harmonisations tu/vous (Kami, Philip Rex) et coquilles des sessions de test.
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

## Remerciements et suite

Nos remerciements vont avec une profonde marque de respect au collectif **Ombres portées**, traducteurs officiels de la gamme Shadowrun en français (Black Book Éditions) : leur immense travail sur la traduction de Shadowrun a guidé la nomenclature de ce mod, et cette traduction s'efforce d'être fidèle à leur œuvre à chaque doute.

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Le fichier continue d'être amélioré : les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonnes runs dans les ombres.
