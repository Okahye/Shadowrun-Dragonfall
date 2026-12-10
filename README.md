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

- **10/12/2026 — v106** (grand passage au crible du PO, 50 corrections) : « Firewing » harmonisé en « Feuerschwinge » partout (23 lignes, dont les accords au féminin de la dragonne et la coquille « Feuershcwinge ») ; « talismongeur » devient « marchand de talismans » (4 lignes, terme SR6 VF) ; « Nuit de la Rage » passe au pluriel « Nuits de la Rage » (10 lignes) ; « smartlink » en minuscules dans les descriptions (les noms d'objets gardent « (Smartlink) »). Vrais bugs réparés : une réplique restée en anglais (l'écran du trid de Blitz), un bloc de dialogue de Glory non traduit, « Dietrich and Glory acquiescent », le jeton cassé « $++(l.race) », accords et conjugaisons (« Bien sûr, si vous ne lui dites pas », « s'est déméné », « fais-le pour moi », « après que… a été épuisée »), le paragraphe manquant de l'intro (« Par chance »), les écrans des terminaux du labo (« hors ligne »), la balise de narration refermée sur l'écoutille du métro. Le crible automatique ressort désormais 0 problème bloquant.
- **10/12/2026 — v105** (coquilles du briefing de Frau Müller) : le « pas » manquant de « Si vous ne me dites pas ce qu'est ce « Bloodline »… », la coordination « ni noir ni blanc », et « Vous devez comprendre, Frau Müller. Je ne peux pas accepter un emploi… » recadrée en deux phrases comme l'anglais.
- **10/12/2026 — v104** (Frau Müller) : « La seule corporation d'Aztlan à opérer en Allemagne » (Aztlan sans article) et le présent de l'indicatif (« Je travaille pour eux depuis… »).
- **10/12/2026 — v103** (suit les retouches de dialogues v101-v102) : « Tueur de dragons » confirmé comme terme canon de l'esprit mentor de Dietrich (SR6 VF, Livre de base) et appliqué partout : les deux « Dragonslayer » restés en anglais, le « Pourfendeur de Dragons » divergent et les épithètes de Vauclair au singulier (« Tueur de Dragon », « tueur de dragon ») sont harmonisées au pluriel officiel ; la réplique d'Aljernon salue désormais le joueur au masculin générique (« Voici venu le tueur de dragons »).
- **10/12/2026 — v100** (complète la v99) : carte « En transit » : plus aucun libellé anglais « Interact » au survol — les interacteurs restés sans étiquette affichent désormais leur nom en français (lampe, lumière rouge clignotante, lumière du générateur, inspecter, rail, pont, lumières de la voie, porte du wagon) ; « PDA chiffré » devient « PDA crypté » partout (objet, objectif, dialogues, survol de la carte) pour harmoniser avec le terme établi du projet. Kreuzbasar : tous les interacteurs des deux versions du hub (haven et a3_haven) sont étiquetés en français — « Réinitialiser la prise de données » (les trois boîtiers de la mission secondaire), poubelle de Mogens, caisse de récompense, graffiti du quai, porte de cave, cliente attablée du café, lampe, lumière clignotante, statue, borne d'arcade — et le manifeste du pack est réparé : les 1355 tailles de fichiers listées correspondent à nouveau exactement aux fichiers réels (correction de 50 entrées, dont 3 corrompues lors de patchs antérieurs).
- **10/12/2026 — v99** (regroupe les étapes intermédiaires v96 à v98) : mission du Policlub Humanis de bout en bout — étiquettes des interacteurs des trois cartes (Cabine téléphonique, Produits chimiques, Terminal Humanis, Pirater le nœud, Caisse de grenades, Râtelier d'armes, Casiers, Panneau de porte, Bouches d'aération, Tourelles, Sortir, Ouvrir la porte…) et noms des objets au survol (Porte de l'armurerie, Porte du bureau du chef, Caméras de sécurité, Tourelles 1 et 2) ; écran de chargement du retour au Kreuzbasar traduit ; relecture du climax de la mission (casse, conjugaisons, accents, noms Alexander et Maxim harmonisés) ; tutoiement/vouvoiement du run harmonisé ; « voiture de métro » devient « wagon » sur l'écran « En transit » ; calques corrigés (sa voix « résonne dans votre oreille » au lieu de « vous emplit l'oreille » ; appel d'Amsel : « Autant maintenant que plus tard », « J'espère vous joindre au bon moment », « train de retour »). Carte « En transit » complète : étiquettes des interacteurs du wagon (boîtier de fusibles, commandes du pont, fusible, trousse de secours, grenade, PDA crypté, ouvrir la porte, inspecter, monter dans le train), boîtier à fusibles rendu lisible (circuits « TOILETTES » et « RAILS » au lieu de « salle de bains » et « circuit »), popup d'ambuscade « C'est lui ! Ouvrez le feu ! », écran de chargement du retour traduit, noms des objets au survol (Porte du wagon 01, Lumière rouge clignotante, Lumière du générateur).
- **10/12/2026 — v95** : correctif matrice de la pharmacie : le portail d'entrée/sortie affiche désormais « Se débrancher » au lieu de « Se brancher » ; coquille corrigée dans le dialogue de Samuel Beckenbauer (« groupe de haine anti-métahumains »).
- **09/12/2026 — v94** : mission de la pharmacie (interacteurs : portes, panneau de l'ascenseur, sorties, cadavre) ; écran de fin de mission et compteur des renforts Knight Errant traduits ; nom de la « Porte de sécurité renforcée » au survol ; écrans d'avancement des compagnons (38 fichiers bonus) ; popups de tutoriel du hub ; relecture du dialogue d'Enstad et « chien de poche » → « larbin ».
- **08/12/2026 — v89** : relecture complète de la carte de l'hôtel Das Kesselhaus : écran de chargement traduit, 205 coquilles corrigées en jeu ; tutoiement harmonisé dans les deux sens pour les PNJ qui tutoient le joueur (Silke, la fêtarde du night-club, Blitz au téléphone) ; journal intime : emphase en astérisques, on feuillette des *pages* ; « là-dehors » pour "out there" ; 54 libellés d'interacteurs ajoutés dans l'hôtel (portes, ordinateurs personnels, objets à ramasser, créditubes) et libellés du hub actualisés.
- **07/12/2026 — v84** : coquilles relevées en jeu (Cafe Cezve, chewing-gum, « un run »), libellés d'interacteurs des cartes du Kreuzbasar, du labo abandonné et de la mission de confiance d'Eiger.
- **07/12/2026 — v83** : finitions de relecture en jeu, écran de chargement du Kreuzbasar, étiquettes d'interacteurs des cartes ; le dépôt reflète désormais l'arborescence du jeu (installation en une seule copie).
- **06/12/2026 — v81** : grande passe de relecture en jeu (207 répliques) : grammaire, registres tu/vous, calques corrigés, codes de saisie des claviers, terminologie alignée sur SR6 VF.
- **05/12/2026 — v74** : coquilles et reformulations relevées en jeu, terminologie SR6 (ork, Matrice, fixer…), tutoiement de Blitz harmonisé.
- **05/12/2026 — v72** : harmonisation tutoiement/vouvoiement, nettoyage typographique, réparations de jetons et de chaînes cassées.
- **03/12/2026 — v63** : pack de contenu `berlin` traduit (1 073 entrées), correctifs de la campagne, publication du glossaire.
- **30/11/2026 — v1** : refonte complète de la traduction : les 18 566 entrées relues une à une, terminologie arbitrée d'après les sources officielles.

## Remerciements et suite

Nos remerciements vont avec une profonde marque de respect au collectif **Ombres portées**, traducteurs officiels de la gamme Shadowrun en français (Black Book Éditions) : leur immense travail sur la traduction de Shadowrun a guidé la nomenclature de ce mod, et cette traduction s'efforce d'être fidèle à leur œuvre à chaque doute.

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Le fichier continue d'être amélioré : les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonnes runs dans les ombres.
