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
- **21/12/2026 (nuit) — 0.188** : le label des exigences corrigé — « REQ » seul (le jeu ajoute ses propres deux points, le double point affiché au magasin est réparé) ; pipeline de déploiement refondu (Drive, dossier Dragonfall Trad, script unique action3) ; 21 584 entrées.
- **21/12/2026 (soir) — 0.187** : la passe de la soirée : écrans de retour réparés (le récit d arrivée restait en anglais après Des Temps Difficiles, le raid Aztechnology, Fausse Bannière, En Transit et les Égouts — 12 apostrophes typographiques corrigées dans les clés) ; le bouton du PDA lit enfin « Karma disponible (N) » au lieu de « Karma dépensé » (la valeur affichée était déjà la bonne) ; le label des exigences raccourci (« REQ : ») ; vague de relecture OGC du Drogenkipe (71 corrections : Frank le responsable de salle, le terminal des clients de l hôtel, l orque d Harfeld, le terminal de fuite) ; 21 584 entrées.
- **21/12/2026 — 0.161-0.186** : grande relecture byte-exact : clés U+2019 (Perception astrale, synopsis Kreuzbasar, épilogues), audit complet des écrans de retour (25/25), harmonisations (smartlink, Policlub Humanis, schéma Panneau), variables de genre neutralisées, « Geistratte » (canon SOX), insécables R6 (517 chaînes), correctif Bandit souriant (13 clés), labels Vent A/B ; guérison des msgid en double (leçon 0.172/0.176) ; arbitrages cycle 2 relectures (Monika) ; correctif BBS Allegiance/épaves ; correctif Schockwellenreiter (« trompez de personne ») ; harmonisation Flux State (canon SR6 VF, 42 occurrences) ; 0.185 : relectures OGC des convos d ouverture ; 0.186 : vague OGC convos #5-#6 (32 corrections : mort de Monika, étranger du bar) ; crible R3+R4 RAS ; 21 582 entrées.

- **20/12/2026, v152-v160** : file d'attente traitée (174 ajouts, 29 corrections SR6/élision, 20 987 entrées en v153) ; relectures (fusil de précision, fusil à pompe, focus de progression, Sorcellerie/Conjuration, « Les Ombres », ANTICRÉNELAGE, « crypté », descriptions de magasin, canon des notifications, tutoiement de Blitz, réponses Silke et coquilles) ; fusion Seattle (551 clés) + écrans de chargement du hub (7 clés) ; harmonisations SR6 et élisions ; DLL : correctifs type 16 (popup de rechargement + boutons Confirmer/Annuler, POST-TRAITEMENT/SANG ET VIOLENCE ACCRUS du PDA, survols de la progression et des boutons, label « Prêt » des objets prêtés via pont ProcessText mémoisé) + revue type 15 (arbitrages UI : AE, Portée, ESP, Persona, Sauvegarde auto, Perso, Quitter, Genre, Échec de la mission, Baisse de la réserve, Bras g./Jambe d., Dispersion élargie) + glossaire. **v160 = notre dernière DLL fonctionnelle (empreinte dbe33ed8).**
- **19/12/2026, v133 à v151** : architecture v3 native sans BepInEx, pont DLL pour l'interface et le contenu, finales et épilogues traduits, relecture outillée, Berlin consolidé dans `DragonfallExtended.po` / `.mo` avec retrait de `berlin.po` / `.mo`, harmonisations SR6 et corrections d'affichage.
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
