# Shadowrun: Dragonfall - Director's Cut — Traduction française

Traduction française complète de **Shadowrun: Dragonfall - Director's Cut** :
campagne, interface, menus, notifications, dialogues et descriptions, le tout
porté par un catalogue de traduction unique (gettext) et un pont de
localisation intégré au jeu.

## Contenu

- **La campagne intégrale en français** (dialogues, narration, choix,
  objectifs, descriptions) via les fichiers de localisation `.po` / `.mo`
- **Toute l'interface du moteur en français** : menu principal, écrans de
  création de personnage, karma, options, notifications d'objets, libellés
  d'interaction — par un pont de localisation patché dans la DLL du jeu
  (`Dragonfall_Data/Managed/Assembly-CSharp.dll`, remplacée par le patch)
- **Le pack berlinois, consolidé dans le catalogue unique** (`DragonfallExtended.po` / `.mo`)
  et la clé de registre de langue

## Installation (3 gestes)

Prérequis : une installation propre du jeu (Steam, GOG ou autre), en version
1.0 ou supérieure.

1. Téléchargez l'archive du dépôt (bouton **Code → Download ZIP**)
2. Extrayez son contenu dans le dossier du jeu (fusionnez avec les dossiers
   existants — `Dragonfall_Data/` s'imbrique) puis double-cliquez sur
   **`Passer_le_jeu_en_francais.reg`** et acceptez la fusion
3. Lancez le jeu : c'est en français, du menu principal aux dialogues,
   dès le premier lancement

Aucune dépendance : pas de framework de modding, pas d'exécutable annexe.

> Si le fichier `.reg` est refusé, lancez le jeu une fois (il crée sa clé au
> registre), fermez-le, puis double-cliquez à nouveau.
> Si la « vérification de l'intégrité des fichiers » de Steam réécrit la
> DLL, recopiez simplement la DLL du patch par-dessus.

## Désinstallation

Supprimez les fichiers de localisation livrés dans
`Dragonfall_Data/StreamingAssets/ContentPacks/` (`DragonfallExtended/data/loc/fr/`), puis restaurez la DLL
d'origine via la vérification d'intégrité de Steam (ou depuis votre sauvegarde
de la DLL vanilla). Le fichier `.reg` peut rester : la langue revient à
l'anglais en absence de catalogues.

## Questions fréquentes

- **Mes sauvegardes ?** Elles ne sont pas touchées : la traduction vit dans
  des fichiers séparés de vos sauvegardes.
- **Une voix off en français ?** Non incluse : cette traduction est
  indépendante de tout autre mod.
- **Le début d'une nouvelle campagne s'affiche en anglais ?** Non : le pont
  de localisation couvre les écrans de campagne dès le premier lancement.

## Choix de traduction

Les arbitrages terminologiques (univers Shadowrun, Sixth World / SR6 en tant
que référence canonique française, registres des personnages) sont documentés
dans `GLOSSAIRE.md`.

## Remerciements

Nos remerciements vont avec une profonde marque de respect au collectif **Ombres portées**, traducteurs officiels de la gamme Shadowrun en français (Black Book Éditions) : leur immense travail sur la traduction de Shadowrun a guidé la nomenclature de ce mod, et cette traduction s'efforce d'être fidèle à leur œuvre à chaque doute.

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonnes runs dans les ombres.

## Changelog

- **02/01/2027, 0.207** : 21811 entrées uniques ; ajouts : 3, suppressions : 0, msgstr modifiés : 550 ; répartition : convos a1_hotel_s1 (LE DROGENKIPPE) (17 conversations) : 115 entrées modifiées; convos a2_subwayslums_s1 (DES TEMPS DIFFICILES) (11 conversations) : 81 entrées modifiées; convos haven (LE KREUZBASAR) (8 conversations) : 65 entrées modifiées; convos a1_intro_s2 (LE RUN DU MANOIR HARFELD) (6 conversations) : 63 entrées modifiées; convos a2_pharma_s1 (FAIRE LE MÉNAGE) (12 conversations) : 60 entrées modifiées; convos a2_humanis_s1 (FAUSSE BANNIÈRE) (10 conversations) : 50 entrées modifiées; autres groupes : 100 entrées ; sans référence : 16 entrées modifiées, 3 entrées ajoutées ; MO recompilé ; autres fichiers : GLOSSAIRE.md
- **31/12/2026, 0.206** : 21808 entrées uniques ; ajouts : 1, suppressions : 4, msgstr modifiés : 11 ; répartition : carte a3_endgame_altending_s1 (UN AN PLUS TARD) : 1 entrée modifiée; carte a3_endgame_s1 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 1 entrée modifiée; carte a3_endgame_s2 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 1 entrée modifiée; carte a3_endgame_s3 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 1 entrée modifiée; carte a3_endgame_s5 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 1 entrée modifiée ; sans référence : 6 entrées modifiées, 1 entrée ajoutée, 4 entrées supprimées ; MO recompilé
- **31/12/2026, 0.205** : 21811 entrées uniques ; ajouts : 0, suppressions : 0, msgstr modifiés : 1 ; répartition : carte a3_endgame_s5 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 1 entrée modifiée ; MO recompilé
- **31/12/2026, 0.204** : 21811 entrées uniques ; ajouts : 0, suppressions : 3, msgstr modifiés : 0 ; répartition : carte a3_endgame_s5 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 3 entrées supprimées ; MO recompilé
- **31/12/2026, 0.203** : 21814 entrées uniques ; ajouts : 21, suppressions : 62, msgstr modifiés : 11 ; répartition : carte a3_apexrising_s2 (L'ASCENSION D'APEX) : 1 entrée modifiée, 1 entrée supprimée; convos a3_endgame_altending_s1 (UN AN PLUS TARD) (1 conversation) : 1 entrée ajoutée, 1 entrée supprimée; convos a3_haven (LE KREUZBASAR) (1 conversation) : 1 entrée ajoutée, 1 entrée supprimée; convos sans carte (1 conversation) : 1 entrée ajoutée, 1 entrée supprimée; carte a1_hotel_s1 (LE DROGENKIPPE) : 1 entrée modifiée; carte a3_endgame_s3 (RETOUR À HARFELD → LE LABO SOUTERRAIN → PANACEA → DANS LES TÉNÈBRES → DRAGONFALL) : 1 entrée supprimée; autres groupes : 2 entrées ; sans référence : 7 entrées modifiées, 18 entrées ajoutées, 57 entrées supprimées ; MO recompilé
- **31/12/2026, 0.202** : 21855 entrées uniques ; ajouts : 4, suppressions : 4, msgstr modifiés : 2 ; répartition : convos a3_endgame_altending_s1 (UN AN PLUS TARD) (2 conversations) : 2 entrées modifiées, 3 entrées ajoutées, 3 entrées supprimées ; sans référence : 1 entrée ajoutée, 1 entrée supprimée ; MO recompilé
- **28/12/2026, 0.201** : 21855 entrées uniques ; ajouts : 11, suppressions : 9, msgstr modifiés : 3090 ; répartition : convos a3_haven (LE KREUZBASAR) (34 conversations) : 534 entrées modifiées; convos bonus_trust_glory_s1 (FEUERSTELLE) (27 conversations) : 406 entrées modifiées; convos bonus_trust_eiger_s1 (L'INGÉNIEUR) (9 conversations) : 250 entrées modifiées; convos a2_lodge_s1 (RUN D'ESSAI) (30 conversations) : 249 entrées modifiées; convos bonus_trust_blitz_s1 (RÉGLER LES DETTES) (36 conversations) : 237 entrées modifiées; convos a3_apexrising_s1 (L'ASCENSION D'APEX) (14 conversations) : 204 entrées modifiées; autres groupes : 1184 entrées ; sans référence : 26 entrées modifiées, 11 entrées ajoutées, 9 entrées supprimées ; MO recompilé ; autres fichiers : GLOSSAIRE.md
- **27/12/2026, 0.200** : 21853 entrées uniques ; ajouts : 46, suppressions : 0, msgstr modifiés : 266 ; répartition : convos a2_abandonedlab_s1 (CONFINEMENT) (15 conversations) : 124 entrées modifiées; convos a2_pharma_s1 (FAIRE LE MÉNAGE) (6 conversations) : 29 entrées modifiées; convos a2_subwayslums_s1 (DES TEMPS DIFFICILES) (4 conversations) : 11 entrées modifiées; convos a3_haven (LE KREUZBASAR) (3 conversations) : 8 entrées modifiées; convos a2_lightsout_s1 (EN TRANSIT) (1 conversation) : 4 entrées modifiées ; sans référence : 90 entrées modifiées, 46 entrées ajoutées ; MO recompilé
- **26/12/2026, 0.199** : 21807 entrées uniques ; ajouts : 29, suppressions : 1, msgstr modifiés : 468 ; répartition : convos haven (8 conversations) : 104 entrées modifiées; convos a1_hotel_s1 (LE DROGENKIPPE) (11 conversations) : 87 entrées modifiées; convos bonus_trust_eiger_s1 (L'INGÉNIEUR) (2 conversations) : 45 entrées modifiées; convos a2_subwayslums_s1 (DES TEMPS DIFFICILES) (2 conversations) : 41 entrées modifiées; convos a2_humanis_s2 (FAUSSE BANNIÈRE) (10 conversations) : 24 entrées modifiées; convos a2_humanis_s1 (FAUSSE BANNIÈRE) (9 conversations) : 22 entrées modifiées; autres groupes : 61 entrées ; sans référence : 84 entrées modifiées, 29 entrées ajoutées, 1 entrée supprimée ; MO recompilé ; DLL modifiée
- **24/12/2026, 0.198** : 21779 entrées uniques ; ajouts : 0, suppressions : 0, msgstr modifiés : 2 ; répartition : carte a2_lodge_s1 (TOUR D'ESSAI) : 2 entrées modifiées ; MO recompilé
- **22/12/2026 — 0.197** : file v197 traitée (Stressed Suit → Cadre stressé) ; 21 699 entrées.
- **22/12/2026 — 0.196** : file v196 traitée (36 clés ajoutées, correction msgid a2_lodge_s1, 3 msgstr Blitz/Kami) ; 21 699 entrées.
- **22/12/2026, 0.194-0.195** : 0.194, file v194 traitée (Persona en minuscule, harmonisations nuyen / Flux State / U-Bahn / ork / paydata, Dragonfall, ellipses, Console de contrôle, espaces insécables, cuir de moto) ; 245 msgstr modifiés. 0.195, file v195 traitée (Eiger, Dietrich, portes du Run Pharma, PDA Amsel) ; 9 msgstr modifiés, 21 663 entrées.
- **22/12/2026 — 0.193** : le grand lot d'harmonisation — les 7 parqués de la v188 réparés (les insécables cassaient les ancres), 3 harmonisations de sécurité, **le chantier SORTS achevé** (le Grimoire des Sorts SR6 VF du Drive comme source : Sphère de foudre, Boule de feu, Lance-flammes, Éclair de force, Soins, les accents du Noyau Électrique, la notation maison dégâts PV/PA/tours partout), **le chantier MATRICE achevé** (CI partout, l'ESP unifié, Datajack révisé), les 5 noms non traduits (Feu de foyer, Stim-Chien, Tir traceur, Munitions traceuses), la maxime appliquée (les calques raccourcis) ; 21 663 entrées. La hiérarchie des sources gravée : le glossaire prime, le SR6 inspire, les entrées se révisent.
- **22/12/2026 — 0.192** : 49 clés interacteurs neuves, chantier interacteurs des 21 cartes achevé (plaques de groupes Gardes/Zonards/Civils/Shadowrunners, matrices de bureau/cellules/porte/sécurité, lecteurs d'autorisation harmonisés, PNJ du manoir et du Drogenkippe, noms de props, nœuds d'histoire type 24) ; typologie raffinée 15-25 gravée au workflow ; 21 663 entrées.
- **22/12/2026 — 0.191** : lot v188 (160 correctifs OGC des relectures convos 35-43 + Beckenbauer) + 18 clés neuves d'interacteurs (caméras de sécurité du run pharma, tourelle du decker, consoles, cellule du rigger, ventilation du manoir) ; 21 614 entrées. Le PO périmé de loc/fr remplacé au passage ; type 12 (noms de props) validé en jeu par le run pharma.
- **21/12/2026 — 0.190** : badges d'attributs de l'écran de Karma traduits en jeu (Fo/Ra/In/Vo/Ch/Co) par un patch DLL en surimpression (overlay) sur les icônes, avec les clés internes stats-XX-icon au catalogue ; 21 596 entrées.
- **21/12/2026 — 0.189** : passe SR6 des compétences (Ranged Combat → « Armes à feu », Decking → « Piratage », Thrown Weapons → « Armes de jet », + 69 cascades dont les 52 étiquettes de test « Decking ») ; début de la relecture du hub (4 corrections, convo de Paul Amsel) ; 21 590 entrées.
- **21/12/2026 — 0.188** : label des exigences (« REQ » seul, le jeu ajoute ses propres deux points) ; 21 584 entrées. — **0.187** : écrans de retour réparés (5 écrans, 12 apostrophes typographiques, tous validés en jeu), « Karma disponible (N) » au PDA, vague de relecture du Drogenkippe (71 corrections).
- **21/12/2026 — 0.161-0.186** : grande relecture byte-exact : clés U+2019, écrans de retour (25/25), harmonisations (smartlink, Policlub Humanis, Flux State), « Geistratte » (canon SOX), insécables R6 (517 chaînes), guérison des msgid en double, relectures OGC des convos d'ouverture ; 21 582 entrées.
- **20/12/2026 — 0.152-0.160** : fusion Seattle (551 clés), harmonisations SR6 (fusil à pompe, ANTICRÉNELAGE, Sorcellerie/Conjuration…), correctifs DLL type 16 (rechargement, PDA, survols, « Prêté » des objets via le pont ProcessText), revue type 15 ; **v160 = DLL de référence (dbe33ed8)**.
- **19/12/2026 — v133-0.151** : architecture v3 native (pont DLL gettext, fin de BepInEx), Berlin consolidé dans le catalogue unique, finales et épilogues, harmonisations SR6.
- **18/12/2026 — v132** : sortie Blitz relue, 12 écrans de fin, hub complet (café, boutiques, portes).
- **16/12/2026 — v131** : mission de confiance de Blitz (braquage), harmonisation matrice au canon SR6.
- **15/12/2026 — v129** : mission de confiance d'Eiger, « Karma disponible » et « Équipé » au magasin.
- **14/12/2026 — v128** : dialogue Bannik/Dr X, écrans d'avancement de l'équipage.
- **13/12/2026 — v125-0.127** : architecture 100 % additive, injecteur runtime, interface du moteur couverte ; Berlin livré avec son .mo harmonisé.
- **12/12/2026 — v122-0.124** : raid Aztechnology complet, mission OTK, correctif de l'interacteur U-Bahn.
- **11/12/2026 — v108-0.121** : missions secondaires de bout en bout (Aztechnology, AG Chemie, égouts, pharmacie, labo abandonné : 81 interactions), insécables généralisés (4 384 chaînes), « carte d'accès », terminologie des panneaux.
- **10/12/2026 — v99-0.107** : grand criblage du PO (50 corrections, canon SR6), Policlub Humanis, En transit, Des temps difficiles, manifeste du pack réparé.
- **08-09/12/2026 — v89-0.98** : relecture de l'hôtel Das Kesselhaus (205 coquilles), mission de la pharmacie, avancements des compagnons, tutoriels du hub.
- **06-07/12/2026 — v81-0.87** : grande relecture en jeu (207 répliques), interacteurs du Kreuzbasar, arborescence du dépôt alignée sur le jeu.
- **03-05/12/2026 — v63-0.80** : pack berlin traduit (1 073 entrées), harmonisations tutoiement/vouvoiement, terminologie SR6 (ork, Matrice, fixer).
- **30/11/2026 — v1** : refonte complète de la traduction : 18 566 entrées relues une à une.
