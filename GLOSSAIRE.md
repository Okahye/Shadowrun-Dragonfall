# Glossaire de traduction — Shadowrun: Dragonfall (Français)

> Document de référence consolidant la totalité du travail de traduction réalisé (versions v53b à v89, publiées sur GitHub).
> Statut : publié sur GitHub (Okahye/Shadowrun-Dragonfall, 08/12/2026).
> Format bilingue : terme anglais → traduction française canonique, avec justification.

## 0. Philosophie d'adaptation (maxime)

> **Écrire pour l'écran, pas pour la page.** La VF est une adaptation, pas une traduction : chaque ligne est écrite pour être lue vite, à voix haute, pendant que l'action défile.

- **Test unique pour toute retouche** : la ligne se lit-elle plus vite et plus fort à l'oral ? Si non, on garde la version existante.
- **Priorités** : rythme de la phrase (courtes, coupées) ; oralité (idiomes vifs plutôt que calques) ; aller à l'essentiel — couper ce que l'écran montre déjà, condenser plutôt que délayer.
- **Deux limites infranchissables** : jamais contredire le caractère établi d'un perso (ex. Glory reste froide et stoïque, même si une ligne plus « drôle » serait plus percutante) ; pas de réécriture qui invente du sens absent de l'original — gymnastique rarissime, seulement si elle rend vraiment la ligne plus efficace.
- **La concision ne coûte jamais la clarté du référent** : on raccourcit un terme (« le coffre-fort des données » → « le coffre-fort ») seulement si le contexte lève l'ambiguïté ; au moindre doute sur ce dont on parle, garder le terme complet (cf. CQ-183).

## 1. Mode d'emploi

- **RÈGLE FIGÉE** : décision définitive, à appliquer partout, y compris rétroactivement.
- **LAISSER TEL QUEL** : le terme reste en anglais (indiqué dans la colonne traduction).
- **HIÉRARCHIE DES SOURCES TERMINOLOGIQUES (RÈGLE FIGÉE, v73)** : pour tout doute terminologique, consulter dans l'ordre : **0)** le présent glossaire (décisions déjà tranchées, ne pas re-vérifier) ; **1) SR6 VF (Black Book Éditions)** — livre de base puis extensions (corpus OCR), source officielle de référence, toute décision y prise est canonique ; **2) la traduction officielle VF de Shadowrun Returns** (srr_officiel_decompile.csv) pour les termes propres aux jeux vidéo si SR6 ne tranche pas ; **3) en dernier recours seulement** les sources externes (wikis, forums), non fiabilisées : à signaler comme telles dans le suivi et à ne jamais figer sans contre-vérification. Tout terme absent des trois sources reste en VO avec signalement.
- **ARTEFACT EXCLU** : faux terme issu du découpage statistique (mot courant, fragment de phrase). Consigné ici uniquement pour ne pas le réintroduire.
- Les termes sont classés par contexte d'apparition : dialogues, scènes, fiches de personnages, objets, autres.

## 2. Règles de style et de traduction (transversales)

### 2.1 Registres et personnes
- **Vouvoiement** entre le joueur et les PNJ ; **tutoiement** entre le joueur et ses coéquipiers (Glory, Dietrich, Eiger, Blitz...), ainsi qu'entre coéquipiers.
- **Narration {{GM}}** : toujours adressée au « vous » (deuxième personne du pluriel), même en dialogue tutoyé.
- **Glory est une femme** : accords au féminin dans toutes ses répliques et narrations.
- Ton familier/argot des rues conservé (chummer, drek, slot, geek, **trog** — confirmé SR6 : Livre de base « trog *n.* (vulgaire) ork-e ou troll-e », pluriel « trogs », Streetpedia/Compagnon/30 Nuits à l'identique) ; registre soutenu pour les corporations et PNJ formels.
- **Dietrich tutoie le joueur et l'appelle « patron »** ; **Blitz dit « chef »** (convention des relectures en jeu, v77).
- **« run » masculin** (règle SR6 VF, Livre de base 2020 : exclusivement masculin) : un run, le run, ce run, du run.
- **PNJ qui tutoie le joueur** : dès qu'un PNJ tutoie le joueur (intimité narrative établie, ex. Silke, la fêtarde du Kesselhaus, Blitz au téléphone), harmoniser TOUT son convo en tutoiement, ET les répliques/responsetext du joueur qui le vouvoient encore. Les blocs de narration {{GM}} restent au « vous ».
- **Entry (d'un journal intime)** → **Page** (CQ-203) : « Lire la première page. » On feuillette les pages d'un journal ; « entrée » est le calque technique de "entry". Alternative possible : « note ».
- **Out there** → **Là-dehors** (CQ-204) : « Il y a encore des gangers, là-dehors. » Jamais un « dehors » pelé en fin de phrase : c'est un calque sec. « dehors » seul reste acceptable si réellement « outside » (sortir dehors) ; pour "out there" spatial/idiomatique → « là-dehors ».
- **CAPS d'emphase de l'EN → astérisques en FR** (CQ-199) : quand l'anglais crie un mot en MAJUSCULES pour l'emphase (ex. « LIKE », « MOUTHWASH »), le FR n'agrandit pas : *style*, *bain de bouche*. Ne s'applique pas aux acronymes, sigles, noms propres en MAJUSCULES légitimes, ni aux acclamations (« OK OK OK », « hahaha »). Ne s'applique PAS non plus aux écrans de terminaux/UI : le tout-caps y est le style légitime des interfaces (CONTRÔLE, ERREUR, ACCÈS...) — la règle vise uniquement la PROSE (journaux intimes, lettres, dialogues).

### 2.2 Terminologie magique (décision SR6, arbitrée par HawK-EyE)
- **Spellcasting → Sorcellerie** (les mages lancent des **sortilèges** via Sorcellerie).
- **Conjuring → Conjuration** (les conjurateurs **invoquent** des esprits ; actions « Lancer un sort », « Invoquer un esprit », « Bannissement »).
- L'ancienne proposition « Incantation/Invocation » est **abandonnée**. « Prestidigitation » proscrit (magicien de foire).

### 2.3 Germanismes et noms propres
- Noms propres allemands **non traduits** : Kreuzbasar, Feuerstelle, Kreuzritter, Saeder-Krupp, Diehl Defense, Flux, etc.
- Termes du lore laissés en anglais (jargon Shadowrun) : **APEX** (sans article), **decker**, **kiez**, **burnout** (sans majuscule), **Harrow**, etc.

### 2.4 Typographie et format
- Ponctuation française : espace (insécable en jeu) avant « ! ? : ; », guillemets français « ».
- TYPOGRAPHIE IN-GAME (10/12, suite 119) : les insécables sont réels et automatisés — OUTIL_insecables.py v1.1 insère U+00A0 (pas U+202F, meilleure compatibilité polices) devant ! ? ; : et », après «, et entre doubles ponctuations (!! ?? !?), balises/jetons protégés. Appliqué au PO une fois pour toutes (4 384 chaînes, suite 119) : les NOUVELLES traductions doivent être écrites avec espace simple, l'outil se réapplique idempotemment en fin de passe (ou réappliquer après chaque LOT). Jamais dans les patchs d'octets .srm (U+00A0 = 2 octets).
- Balises de format préservées à l'identique : {{GM}}...{{/GM}} (narration), {{CC}}...{{/CC}} (choix/étiquettes), jetons $(l.name), $(l.freund), $(s.race), etc. — jamais traduits.
- Les retours à la ligne du msgid doivent se retrouver à l'identique dans le msgstr (contrôle Poedit).
- Abords mécaniques : « 5 dégâts PV », « 1 dégât PA », « 16 DÉG » (abrégé), « Recharge : N », « Coût : N PA », « Dure 3 tours ».


### 2.5 Conventions réutilisables hors Dragonfall (v64-v73, pour Shadowrun: Hong Kong, scénarios Berlin, etc.)

> Cette section consolide les conventions découvertes/appliquées après la v63, utiles pour TOUTE traduction Shadowrun ultérieure.
> Règle d'entretien : une entrée s'ajoute AU MOMENT où une correction fixe une convention réutilisable (pas de re-scan global) ;
> à chaque publication, audit rapide du diff du lot seulement.

- **memory stick** → **« clé USB »** (jamais « clé de mémoire » ni « puce mémoire »). Terme naturel FR, valable pour tout objet données du VIe siècle. (v72)
- **"WATCH ME" (étiquette d'un média/disque)** → **« LISEZ MOI »**, référence assumée aux fichiers lisezmoi/readme. Choix HawK-EyE. (v73)
- **"<Lieu> Code" / "<Room> 405 Code" (objets keycode, journaux de quête)** → **« Code de X »** (ex. « Code de la chambre 405 »). Un code = SINGULIER ; un objet de code de quête mystérieux reste « Code mystérieux », pas « Nombres mystérieux » (l'EN "Mysterious Numbers" est trompeur : en jeu c'est UN code). (v73)
- **Flux-State (pan-européen)** → **« Flux State »**, sans trait d'union, toujours en anglais. Harmonisé v64 ; usage constant dans Dragonfall et les scénarios Berlin.
- **megaplex (agglomération Berlin/Ruhr)** → **« Ruhrplex »**. Le lore FR des éditions allemandes/utilisé en jeu ; jamais « mégaplexe ». (v62)
- **Tutoiement du joueur** : coéquipiers (règle existante) ET tout PNJ dès qu'une intimité narrative est établie (cas Silke, tutoiement après la restitution de l'objet personnel au hub). À l'inverse, Feuerschwinge/dragons : registre en majuscules, vouvoiement par défaut, tutoiement menaçant possible à trancher locuteur par locuteur. (v72)
- **Tueur de la Matrice** (surnom médiatique, Harrow/APEX) : article défini + majuscules à « Matrice » ; traduire "Matrix Killer" toujours identique. (v64)- **IC (Intrusion Countermeasures)** → **« CI » — contre-mesures d'intrusion : sigle français canonique du livre de base SR6 VF (Black Book Éditions), FÉMININ** (« une CI », « une CI noire », « des CI tueuses », « une CI hostile », « une CI goudronnante »). Lexique SR6 : « glace *n.f.* contre-mesures d'intrusion (**CI**) ; de l'anglais "IC" ou "ice" » ; argot connexe : « glacier » (serveur bourré de CI). Jamais « IC » dans les msgstr ; « IC » reste tel quel dans les msgid. Accords : « CI blanche », « des CI noires » ; « programmes CI » (masculin : « programme » porte l'accord). RÈGLE FIGÉE du projet : en cas de doute terminologique, suivre le livre officiel SR6. (v73)

- **Surnoms/insultes de dragon en VO capitale** ("LIBÈRE-MOI") : conserver les MAJUSCULES, registre biblique/menace. (v72)
- **Contrôle qualité avant publication** : scan des espaces de largeur nulle (U+200B) et doubles espaces parasites hors ASCII-art ; vérifier accords des participes passés après « ont été » ; apostrophes jamais suivies d'un espace. (v73)
- **BBS Shadowland** : doubles espaces d'alignement = VOLONTAIRES (imitation du formatage des posts) ; timestamps/signatures "- Pseudo <hh:mm:ss/jj-mm-aa>" non traduits. (v72)


### 2.6 Glossaire officiel SR6 « Aides de Jeu » — Liste de termes (canon prioritaire)
- **Source** : SR6 Aides de Jeu (Black Book Éditions), page « Glossaire — Liste de termes » (capture HawK-EyE 06/12/2026, page non capturée par l'extraction du corpus : à traiter comme niveau 1 de la hiérarchie des sources, donc RÈGLE FIGÉE et prioritaire sur tout usage divergent).
- **BTL** : « Better Than Life », forme de simsense très amplifié, illégale et très addictive → LAISSER EN « BTL » (PO conforme, 29 occurrences).
- **Choc d'éjection** : désorientation résultant d'une éjection forcée de la Matrice (absent du PO Dragonfall à ce jour).
- **CI** : contre-mesure d'intrusion, argot pour logiciel de sécurité (déjà figé v73, féminin).
- **CI Noire** : programme défensif de la Matrice, capable de causer des dégâts physiques voire la mort d'un decker hors Matrice (accord féminin déjà figé v73).
- **Créditube** : petit cylindre en plastique contenant des nuYens, pouvant aussi contenir des IDs → LE terme FR canonique du « credstick », appliqué partout (dialogues, fiches, objets, libellés des interacteurs) ; « credstick » ne subsiste qu'en anglais dans les sources.
- **Cyberdeck** : conservé EN (PO conforme). **Cyberware** : conservé EN.
- **Fixer** : revendeur d'objets volés → conservé EN (figé v73).
- **Jack** : un datajack, généralement implanté dans le crâne, pour entrer dans la Matrice. **Jackpoint** : point physique d'accès à la Matrice (PO conforme, 13 occurrences).
- **M. Johnson** : argot pour agent corporatiste restant anonyme (quasi absent du PO Dragonfall).
- **Mec** : « mon pote » (registre familier déjà utilisé). **Merde** : juron courant.
- **Monde de la viande** : argot de decker pour le monde réel hors de la Matrice (à utiliser si l'EN « meat space/meat world » apparaît).
- **Nerps** : antidouleur largement médiatisé et à la mode (absent du PO à ce jour).
- **Nuyen** : monnaie (PO conforme, ¥/nuyen).

### 2.7 Interactions et interacteurs (libellés d'interaction — PRIORITÉ HAUTE)

> Libellés affichés au survol des interacteurs des maps (.srm, champ 31 « Roll Over Text »)
> et actions de dialogue équivalentes. Termes GÉNÉRIQUES et FIGÉS : à réutiliser tels quels
> sur toute future map, scène ou traduction, SANS réinvention locale.

**Termes génériques d'interacteur (champ 31, français canonique) :**

| Anglais / comportement moteur | Français figé | Note |
| --- | --- | --- |
| Matrix entry (interacteur f30==1) | **Se brancher** | TERME GÉNÉRIQUE, décision HawK-EyE 07/12. En vanille le moteur affiche « Jack In » ; ne JAMAIS libeller un point d'entrée Matrice « Utiliser » (masque la fonction). À poser sur tout interacteur f30==1. |
| Jack Out (sortie Matrice) | Se débrancher | Décision HawK-EyE 09/12 (bouton sortie matrice a2_pharma v6) ; remplace « Se déconnecter », symétrie avec « Se brancher ». |
| Hack Node (nœud de contrôle) | Pirater le nœud | |
| Open (porte/contenant) | Ouvrir | |
| Inspect (examen) | Inspecter | |
| Take (objets au sol) | Prendre | ex. équipement van |
| Vent (f30==9) | Bouche d'aération | |
| Elevator (hotspot) | Ascenseur | |
| Enter X (portail de zone) | Entrer dans X | ex. « Entrer dans le manoir » (Enter Manor) |
| « Terminal » (SecurityTerminal) | Terminal | inchangé |
| Exit (portail de sortie de map) | Sortir | générique, ex. sortie de secours fin du run d'intro (WarpDoorTurnBased, a1_intro_s2) |
| Personal Computer / Personal Terminal (f31, behavior=inspect) | **Ordinateur personnel** | décision HawK-EyE 08/12 ; ne JAMAIS libeller « Utiliser » |
| Credstick (f31, behavior=pickup) | **Créditube** | canon SR6 VF ; objet ramassable (v89, a1_hotel) |
| Shipping Crate | **Caisse d'expédition** | v1 agchemie (10/12) ; cf. Crate/Caisse (subwayslums) |
| Sign | **Panneau** | v1 agchemie (10/12) |
| Medical Supplies | **Fournitures médicales** | v1 agchemie (10/12) |
| Search Desk | **Fouiller le bureau** | v1 agchemie (10/12) ; comportement inspect nommé |
| Summon Hearth Spirit | **Appeler l'esprit du foyer** | canon SR6 VF attesté (Noir Total) ; v1 agchemie (10/12) |
| Console (Door/Maintenance/Observation/Elevator) | **Console de la porte / de maintenance / d'observation / d'ascenseur** | v1 agchemie (10/12) ; « Console de la porte » = msgid PO existant |
| Bathroom (vraie pièce, interacteur) | **Toilettes** | v3 subwayslums (10/12) : « Salle de bains » est un FAUX-AMI (calque de Bathroom), BANNI du corpus. Signalement HawK-EyE. |
| Stairwell (caption f20 « stairwell ») | **Cage d'escalier** | v2 subwayslums (10/12) : le prop Inspect_Bathroom @220981 est libellé par sa CAPTION (« La cage d'escalier semble s'être complètement effondrée »), pas par son nom HBS trompeur. RÈGLE : le nom de prop HBS ne fait pas foi, la caption derrière fait foi. |
| Climb Up (échelle/échafaudage) | **Monter** | v1 sewer (10/12) ; générique escalade |
| Defuse Bomb | **Désamorcer la bombe** | v1 sewer (10/12), x3 |
| Operations Control (console) | **Contrôle des opérations** | v1 sewer (10/12) |
| Pump X Status Console | **Console d'état de la pompe X** | v1 sewer (10/12), pompe 1 et 2 |
| Turbine Controls | **Commandes de la turbine** | v1 sewer (10/12) |
| Van (haven_vehicle_aztechVan01, generic) | **Camionnette** | v3 aztechnologyraid s1 (12/12) ; véhicule visible, generic sans f31 |
| Floodlight (haven_lighting_floodLight, generic) | **Projecteur** | v3 aztechnologyraid s1/s3 (12/12) ; lampes visibles, generic sans f31 |
| Security Cameras (generic, invisible hotspot) | **Caméras de sécurité** | v3 aztechnologyraid s2/s3 (12/12) |
| Secure Door Controls (generic) | **Commandes de porte sécurisée** | v3 aztechnologyraid s2 (12/12) ; style glossaire 2.7 « Commandes de X » |
| Cell Door (asylum_wall_bar01, generic sans f31) | **Ouvrir** | v3 aztechnologyraid s3 (12/12) ; PRÉCÉDENT du « Open Door » moteur signalé par HawK-EyE ; convention Open→Ouvrir |
| FireFX (f31 VIDE, fillf31) | **Feu** | v3 aztechnologyraid s3 (12/12) ; leçon FR8 : f31 vide = défaut moteur EN |

**Conventions d'action dans le PO (dialogues et tests de compétence) :**

- « Fair enough / That's fair / Fair point / Sounds about right » → **jamais « c'est juste »** (calque plat, signalement HawK-EyE 12/12) : rendre l'idée selon le locuteur et le registre — « tu as raison », « je te l'accorde », « soit », « c'est à peu près ça ». Ex. concierge : « Ouais, d'accord, tu as raison. » ; Glory (« Fair point. ») : « Je te l'accorde. »
- « Override (the) (X) door lock » → **« Hacker la porte (de X). »** — convention figée, la
  serrure est sous-entendue ; jamais « Déverrouiller la serrure de la porte » (pompeux).
- « Bypass the (safety) protocols » → **« Hacker les protocoles de sécurité. »** — convention figée 10/12 (suite 109, signalement HawK-EyE) : test Decking des consoles de pompe des égouts (convo 5272e376) ; jamais « Contourner » (fade pour une action Decking).
- « (your) muscle » (le bagarreur de l'équipe) → **« (votre) gros bras »** — canon SR6 VF : archétype « Gros bras » (Feu Nourri, p. 144), attesté aussi Anarchy, Streetpedia, Compagnon du 6e Monde ; jamais « costaud » ni « colosse » (signalement HawK-EyE 10/12, LOT gros bras). Variante : « tough guy » sarcastique en dialogue → **« mon petit dur »**.
- « Matrix Operations » (salle) → **« Opérations matricielles »** (canon SR6 VF, attesté
  Seattle Cité d'Émeraude).
- Entrée Matrice dans les dialogues : « Se brancher » partout ; l'ancien « Se connecter. »
  restant dans le PO est à harmoniser (« Jack in. », test Decking).
- RÈGLE TECHNIQUE : un interacteur d'entrée Matrice (f30==1) sans champ 31 laisse le moteur
  afficher « Jack In » (anglais brut). Toujours poser explicitement « Se brancher ».
- RÈGLE PAR COMPORTEMENT (v89) : le libellé f31 doit suivre le **comportement** de l'interacteur
  (inspect/pickup/door/matrix), pas son nom d'objet : un terminal à inspecter = « Ordinateur
  personnel », un credstick à ramasser = « Créditube », une porte = « Ouvrir », etc.
- LIBELLÉS D'OBJET f31 (nom d'objet préféré au verbe quand l'objet est identifiable) :
  Crate/Crates → « Caisse/Caisses », Scuff Marks → « Éraflures » (harmonisé PO),
  Garbage → « Déchets », Dresser → « Commode », Ladder → « Échelle », Bathroom →
  « Toilettes » (v3, 10/12 : « Salle de bains » BANNI, faux-ami), Garden → « Jardin » ; déplacements : Board Train → « Monter à bord
  du train » (harmonisé PO), Climb Down/Go Downstairs → « Descendre », Climb Up/Go
  Upstairs → « Monter » (subwayslums v1, 10/12).

### 2.7 Fiches, effets et programmes de matrice (harmonisation MO, 13/12)

> Convention dérivée de l'audit table/PO du 13/12 : les 28 corrections d'époque de la table
> (conservées comme OVERRIDE) fixent les règles ci-dessous. Le PO contenait l'erreur, la table
> le canon. À appliquer à toute fiche d'objet, effet ou programme traduit depuis les .mo.

- **Casse « niv. » minuscule** (RÈGLE FIGÉE) : « Erosion Lvl 1 » → « Érosion niv. 1 » — jamais
  « Niv. 1 » (attesté ×8 : Erosion, Medic, Blaster, Suppression).
- **Abréviations moteur conservées dans les lignes de stats** : « Lasts 2 RNDS » → « Dure
  2 RNDS » — ne pas développer en « tours » dans une ligne d'effet abrégée (règle « 16 DÉG »,
  §2.4). Le texte narratif complet, lui, dit « tours ».
- **Déroulé d'effet : « puis » et non « et »** : « Does -75 IP, with ongoing -25 IP » →
  « Inflige -75 PI, puis -25 PI continus » (l'effet initial PRÉCÈDE le continu).
- **Stat « Movement » → « Déplacement »**, sans préposition : « +2 Movement » → « +2
  Déplacement » — jamais « +2 en Mouvement ».
- **Libellés d'action des programmes ESP : l'infinitif verbal** : « Execute Assassin ESP » →
  « Exécuter l'ESP Assassin » — jamais le nom nu « ESP Assassin ».
- **Pas de parenthèse « (ESP) »** : « Creates an Assassin Expert System Program. » →
  « Crée un programme système expert Assassin. » (l'abréviation vit dans le terme ESP
  employé seul, pas rappelée entre parenthèses).
- **« programme d'attaque »** et non « programme offensif » (attaque = le type canon du
  programme de matrice).
- **Datajack → « Prise de données »** en fiche d'objet (le lore garde « datajack » en
  dialogue — §3 : le terme générique discussion).
- **Aimed Throw → « Lancer visé »** (jamais « Lancer ajusté »).
- **Heal Wound I/II → « Guérison I/II »** — concision d'écran, pas « Guérison de blessure » ;
  le verbe des descriptions de la famille : « Guérit » (pas « Soigne »).
- **« Soigne X de N PI »** (verbe + bénéficiaire + quantité) : « Soigne vous-même ou une
  cible alliée de 60 PI. » — pas « Rend 60 PI à X ».
- **Voix passive des fiches mécaniques** : « Accuracy is increased by 15%. » → « La précision
  est augmentée de 15 %. » (le registre des fiches = constat mécanique, pas d'action vive —
  l'inverse de la maxime §0 qui règne en dialogues).
- **« Le pouvoir du Tueur de dragons »**, pas « La puissance » (pouvoir = surnom du sort,
  pas une mesure).
- **Rythme complet, article compris** : « One blade. Single target. » → « Une lame. Une
  cible unique. » — ne pas écorner la phrase pour deux caractères (maxime §0).
- **« {0} HP TO CAST » → « {0} PV POUR RELANCER »** (RÈGLE FIGÉE, 20/12/2026, signalement HawK-EyE,
  arbitrage HawK-EyE après test en jeu, dossier SORT-COUT-PV-CAST-001) : composite AbilityLabel
  (type 9), clé = GABARIT EXACT avec {0} (jamais la chaîne affichée, ni une clé avec \n qui ne
  matche pas le code). Sens : coût en PV pour RELANCER le sort avant la fin de sa recharge
  (mécanique de relance anticipée : 4 PV x tours de recharge restants + Force du sort,
  Constants.MAGE_COOLDOWN_DAMAGE) ; n'apparaît qu'avec l'horloge de recharge, un lancement
  normal ne coûte rien. {0} = valeur négative (« -20 PV POUR RELANCER »). Ne jamais traduire
  par « tours »/« recharge » ici.

## 3. Glossaire EN → FR : règles figées

### RÈGLES FIGÉES v90/v93 (harmonisation SR6 des bonus compagnons, 09/12/2026)

- **Flashbang Grenade** → **Grenade assourdissante** (terme d'équipement officiel SR6, Black Book Éditions). Partout, y compris déclinaisons marques : « Grenade assourdissante Esprit / Knight Errant / Renraku ».
- **Adrenal Pump** → **Pompe à adrénaline** (équipement SR6). Partout (objets, capacités, descriptions de Glory). Ne pas confondre avec **Adrenal Contractor** → « Glande surrénale » ni **Enhanced Adrenals** → « Glandes surrénales améliorées » (termes de lore, conservés).
- **Hail of Bullets** → **Pluie de balles** (texte de règle SR6 « pluie de balles »).
- **Razor Specialist I/II** (avancements de Glory) → **Spécialiste des griffes I/II** (harmonisé ; « Rasoirs »/« rasoirs rétractables » reste le terme SR6 pour les implants dans les descriptions).
- **Blade Specialist I** (avancement de Dietrich, compétence Thrown Weapons) → **Spécialiste des armes de jet I**.
- **Thrown Weapons** → **Armes de jet** (catégorie officielle SR6 « Armes de jet, armes de trait » ; remplace « Armes de lancer » pour la compétence).
- **Hydraulic Jack** → **Vérins hydrauliques** (pluriel, équipement SR6).
- **Fray Armor** (capacité de Glory) → **Arracher l'armure**.
- **Compound Attack** → **Attaque Composite**.
- Confirmés SR6 à ne pas retoucher : Réflexes câblés, grenade à fragmentation, Tueur de dragons (esprit mentor), fétiche, Smartlink, esprits/élémentaires liés, Decking (conservé EN).

### RÈGLES FIGÉES v100 (harmonisation « crypté », 10/12/2026)

- **encrypted** → **crypté** (partout : objets, objectifs, dialogues, libellés de carte). Jamais « chiffré ».
  - _Justification_ : Décision arbitrale HawK-EyE 10/12 (CQ-217) : « crypté » est le terme établi du projet (11 occurrences d'origine : PDA crypté, Créditube crypté d'Amsel, Créditube crypté de Silke, messages cryptés, données cryptées, fichier crypté) ; « chiffré », français académiquement plus correct, n'était que 4 occurrences isolées, harmonisées en v100. Règle étendue aux libellés f31 des cartes (PDA crypté).
  - _Exemple_ : « {{GM}}Remettre le PDA crypté.{{/GM}} L'un des attaquants a laissé tomber ceci. »
  - _Ne pas confondre_ : **decrypt/déchiffrer** reste « déchiffrer/déchiffrable » (verbe consacré, inchangé).

### RÈGLE FIGÉE keycard (standardisation v3, 10/12, CQ salve Ezkibel)

- **keycard** → **carte d'accès** (partout : dialogues, objets, libellés de cartes). **Keycard Panel** → **Lecteur de carte** (libellés de cartes, raccourci volontaire).
  - _Justification_ : décision HawK-EyE 10/12 (« on remplace par carte d'accès ? ») : harmonisation totale. Canon SR6 VF attesté : Anarchy, Bazar de l'Hexagone, Compagnon du 6e Monde.
  - _Bannis_ : « keycard » brut, « carte magnétique », « badge » pour keycard (badge non attesté SR6 pour ce sens). LOT 21 remplacements PO (md5 423f1df3, porte E) + cartes v3 abandonedlab_s1 / aztechnologyraid_s3.
  - _Variantes_ : « ACCÈS KEYCARD : » → « ACCÈS PAR CARTE : » (écran, insecable) ; « lecteur de keycard » → « lecteur de carte d'accès ». **Clearance B → AUTORISATION B partout** (11/12, suite 160, décision HawK-EyE : « carte d'autorisation B », « AUTORISATION DE NIVEAU B », « ACCÈS AUTORISATION B UNIQUEMENT » ; l'ancienne variante « habilitation » est BANNIE pour la clearance B, PO v122). « habilitation » reste correct pour les autres concepts (« habilitation de sécurité » AGC, « habilitation Delta », « niveau Oméga »).
  - _Exception mission (11/12, suite 155)_ : la « Executive Keycard » du labo abandonné est harmonisée sur **« Carte d'accès de la Direction »** (item PO + convo lecteur + 2 pickup srm ; v1 « Carte d'accès », v2 « Carte de direction », v3 « Carte d'accès de la Direction », décision HawK-EyE). « carte d'accès » reste la règle générale partout ailleurs.

### RÈGLE FIGÉE Panel (terminologie SR6, 10/12, v4 panneaux)

- **Panel → trois termes selon la nature du dispositif** (le mot « panneau » n'existe JAMAIS au sens « terminal de contrôle » dans le corpus SR6 VF : uniquement idiomes et panneaux solaires) :
  - **lecteur** : tout dispositif de contrôle d'accès qui lit une carte. **Clearance B Panel** → **Lecteur d'autorisation B**, **Executive Clearance Panel** → **Lecteur de la Direction** (11/12, retour HawK-EyE : « Lecteur de la Direction »), **Keycard Panel** → **Lecteur de carte**.
  - **console** : tout terminal de commande. **Generator Control Panel** → **Console de configuration du générateur**, **Explosive Control Panel** → **Console de configuration des explosifs**, **Turret Control Panel** → **Console de contrôle des tourelles**, **Control Panel** → **Console de contrôle**, **LTG Panel** → **Console LTG**, nœuds Matrix « Panel » → **Console**.
  - **boîtier de commande** : les boîtes de commande de porte. **Door Panel** → **Boîtier de commande**, **Side Door Panel** → **Boîtier de commande latéral**, **Freight Elevator Door Panel** → **Boîtier de commande d'ascenseur de fret**.
  - _Justification SR6_ : « Les maglocks sont des serrures électroniques... options de contrôle d'accès » ; « inséré dans le lecteur de cartes d'un maglock » ; « boîtier protégeant le mécanisme interne » du maglock ; console ×86 (console de commande pour rigger). Scanner déjà en place (Scanner biométrique).
  - _Ne pas confondre_ : « panneau de comm » (interphone, physique) et « panneau publicitaire » restent valides en prose.

### RÈGLE FIGÉE Executive (10/12, v134)

- **Executive Wing → « Aile des managers »** ; **executive** (la personne) → **manager**. Décision HawK-EyE 10/12 : « cadre » n'est plus utilisé dans les entreprises modernes, on dit managers/management.
  - Variantes : « Senior Executive » → « manager senior » (ou « Manager senior : » sur les plaques), « Junior Executive » → « manager junior », « executive » générique → « manager ».
  - _Conservés_ : les emplois ADJECTIFS « niveau exécutif », « carte d'accès exécutive » (idiomatiques), et tous les « cadre » non-entreprises : cadre de porte, encadrement, cadre photo, « dans le cadre de », hors-cadre (vidéo).
  - Aucune carte (srm) concernée : les libellés concernés passent par le PO (déploiement porte E).

### RÈGLES FIGÉES v193 — Sorts et abilities (chantier 22/12/2026, source = le corpus SR6 du Drive)

**Source** : le Grimoire des Sorts VF (OCR du G Drive) — LA référence des noms de sorts. Consigne gravée au workflow : toute demande SR6 = aller chercher dans ce corpus, jamais de mémoire.

**Noms de sorts (preuves Grimoire + arbitrage HawK-EyE 22/12)** :
- **Ball Lightning** → **Sphère de foudre** (Grimoire : « Foudre n'affecte qu'une seule cible tandis que Sphère de foudre est un sort à effet de zone »). Arbitrage : « sphère pour la foudre, boule pour le feu — l'haptique ».
- **Fireball** → **Boule de feu** (Grimoire ; l'expression consacrée française).
- **Lightning Bolt** → **Foudre** (déjà correct au canon, confirmé Grimoire).
- **Powerbolt** → **Éclair de force** (Grimoire : « Éclair de force inflige à une cible des dommages physiques ; Sphère de force fait la même chose, mais dans une zone » = Powerball). Remplace « Éclair de puissance » (notion de buff trompeuse).
- **Heal / Heal Wound** → **Soins** (Grimoire ; remplace « Guérison », les deux familles Heal I-V et Heal Wound I-IV).
- **Flamethrower** → **Lance-flammes** (Grimoire ; remplace « Napalm », qui reste le nom des munitions/armes incendiaires).
- **Stunball** → **Sphère étourdissante** (déjà correct au canon, confirmé Grimoire ; « Éclair étourdissant » = Stunbolt).
- **Acid Bolt** → **Trait d'acide** (liberté Dragonfall, pattern « Trait de feu » du Grimoire ; « Flot acide » = Acid Stream).
- **Firebolt** → **Trait de feu** (référence Grimoire, non présent dans le jeu).
- **Nerve Bolt / Hearthfire / DogStim** (créations Dragonfall) : **Décharge nerveuse**, **Feu de foyer**, **Stim-Chien** (construit, arbitrage HawK-EyE — « canin » trop câlin pour une drogue de combat).
- **Tracer Shot / Tracer Rounds** → **Tir traceur / Munitions traceuses** (l'action de tir vs l'équipement, distinction vérifiée dans les fichiers du drone).

**Notations des descriptions d'abilities (règle maison, alignée SR6 VF)** :
- Dégâts : **« X dégâts PV et Y dégât PA »** (jamais « HP DMG », « DÉG », « PA-1 », « DÉG+2 »).
- Durées : **« Dure N tours » / « pendant N tours »** (jamais « RNDS », « Derniers RNDS »).
- Lignes de stats d'armes : **« Dégâts : X, Mun. : Y, Perce-armure : Z »** (aligné sur l'étiquette UI « DÉGÂTS » ; jamais « DMG : », « CAP », ni « Perce-blindage »).
- **Deflect** → **Déviation** (pas « Parade ») ; **Medkit** → **Trousse médicale** ; **Attaque composite** (minuscule) ; **capacités** (jamais « abilités »).

### RÈGLES FIGÉES v193 — La Matrice (passe intégrale 22/12/2026, source = corpus SR6 du Drive)

**Crible** : Hack'n'Slash VF + Livre de base VF (OCR du G Drive).

- **IC → CI** (contre-mesures d'intrusion) : Livre de base « des contre-mesures d'intrusion (CI ou…) ». Les noms d'IC ennemis étaient déjà en CI (« Charge Laser CI 1 », « Brouilleur de CI ») ; les descriptions ont été alignées.
- **ESP** = programme de système expert. Template unique : « Exécuter l'ESP X » (le verbe ne s'omet jamais) et « Crée un programme de système expert (ESP) X. »
- **deck / cyberdeck / Piratage / Matrice** : confirmés SR6 (Hack'n'Slash).
- **Datajack → « Datajack »** (entrée du glossaire RÉVISÉE le 22/12 : vérification faite, le terme SR6 VF « datajack » — jargon conservé, comme commlink — est meilleur que l'ancien « Prise de données ». L'ordre des priorités est inchangé et à ne jamais renverser : LE GLOSSAIRE PRIME (c'est lui qu'on construit), puis le SR6 comme source d'inspiration ; au fil de la traduction, les entrées du glossaire se révisent soit parce que le terme SR6 est meilleur, soit par arbitrage quand on décide qu'un terme SR6 ne convient pas).
- **PI** (points d'intégrité) : notation maison « inflige X PI » partout (le template « pour X PI de dégâts » est proscrit).

### Registre des personnages (tutoiement/vouvoiement, 10/12, v133)

- **Philip Rex** (le « Chevalier-Roi » du labo, convos 53cd96c1 et 53ebc364) : **tutoiement** intégral, ton sarcastique assumé (décision HawK-EyE 10/12). Exception conservée : « Votre Majesté » comme titre royal (l'adresse protocolaire reste en vous). Dans le convo du lodge, la narration reste au vous (décision HawK-EyE), seuls les dialogues sont en tutoiement, y compris l'actrice elfe qui tutoie « Titonius ».

### Multi-contexte (abilities +autre)

- **Heal** → **soigner (contextuel)** (4 occurrences)
  - _Justification_ : Verbe de soins, traduction libre en phase 2.
  - _Exemple_ : « Soigner »

### Autres fichiers de données

- **Current Floor** → **Étage actuel** (5 occurrences)
  - _Justification_ : 5/5 blanches cohérentes (libellé UI ascenseur).
  - _Exemple_ : « Étage actuel: 1 »
- **Earth Elemental Fetish** → **Fétiche d'Élémentaire de Terre** (5 occurrences)
  - _Justification_ : Mécanique vérifiée en jeu : le fétiche INVOQUE un esprit élémentaire (avatar qui se matérialise et combat), pas une décharge. Règle d'objet : 'Fétiche d'Élémentaire de <Terre/Feu/Eau/Air/Toxique> Force <N>'. Cohérent avec ton arbitrage. | Règle figée antérieure.
  - _Exemple_ : « Fétiche d'Élémentaire de Terre Force 6 »
- **Elemental Fetish** → **Fétiche d'Élémentaire** (10 occurrences)
  - _Justification_ : Mécanique vérifiée en jeu : le fétiche INVOQUE un esprit élémentaire (avatar qui se matérialise et combat), pas une décharge. Règle d'objet : 'Fétiche d'Élémentaire de <Terre/Feu/Eau/Air/Toxique> Force <N>'. Cohérent avec ton arbitrage. | Règle figée antérieure : 'Fétiche d'Élémentaire de <X> Force <N>'.
  - _Exemple_ : « Fétiche d'Élémentaire de Terre Force 6 »
- **Fire Elemental Fetish** → **Fétiche d'Élémentaire de Feu** (5 occurrences)
  - _Justification_ : Mécanique vérifiée en jeu : le fétiche INVOQUE un esprit élémentaire (avatar qui se matérialise et combat), pas une décharge. Règle d'objet : 'Fétiche d'Élémentaire de <Terre/Feu/Eau/Air/Toxique> Force <N>'. Cohérent avec ton arbitrage. | Règle figée antérieure.
  - _Exemple_ : « Fétiche de Feu élémentaire de Force 4 »
- **Lightning AOE** → **Foudre (zone)** (4 occurrences)
  - _Justification_ : Capacité : effet foudre en zone.
  - _Exemple_ : « Attaque de foudre de zone qui fait 14 DÉG et PA-1. Retire 1 point d'Armure aux cibles affectées. »
- **Smartlink** → **smartlink (tel quel, minuscule)** (6 occurrences)
  - _Justification_ : CONFIRMÉ SR6 FR (Livre de base p.50) : 'sans smartlink ou dont le smartlink est désactivé'. Jamais traduit.
  - _Exemple_ : « SCK Model 100 (Smartlink) »

### Multi-contexte (autre (chars))

- **Ability / Skill / Attribute (taxonomie des capacités)** → **ability -> capacité | skill -> compétence | attribute -> attribut** (ability' ~40+, artefact 'Gain Ability' s… occurrences)
  - _Justification_ : Décision arbitrale : taxonomie des capacités fixée. Les ATTRIBUTS restent attributs, les SKILLS sont les compétences, et les ABILITIES (introduites par Dragonfall, inexistantes comme mécanique dans l'officiel SRR : 2 usages narratifs seulement) sont les CAPACITÉS. 'gains an ability' -> 'acquiert/gagne une capacité' (dé…
  - _Exemple_ : « Eiger acquiert une capacité qui peut cibler deux ennemis en une seule action. Coût: 1 AP. »

### Multi-contexte (autre (items/chars))

- **N HP DMG / N AP DMG (motif de dégâts composés)** → **N dégât(s) PV / N dégât(s) PA (dégâts juste après le chiffre, accord singulier/pluriel)** (dizaines (fiches de capacités) occurrences)
  - _Justification_ : Décision arbitrale : on dit 'dégâts de points de vie' ou 'dégâts de points d'action', donc le mot dégâts suit immédiatement le chiffre : '5 dégâts PV', '1 dégât PA'. Exemples : 'targets take 5 HP DMG and 1 AP DMG' -> 'les cibles subissent 5 dégâts PV et 1 dégât PA'. Ne pas confondre avec le DMG simple ('16 DMG' -> '16 …
  - _Exemple_ : « Le Tueur de Dragons : '...les cibles subissent 5 dégâts PV et 1 dégât PA. Coût: 1 PA. Durée: 3.' »

### Multi-contexte (autre +chars)

- **AOE** → **zone** (5 occurrences)
  - _Justification_ : SR6 FR : 'aire d'effet'/'sort de zone' ; dans les capacités du jeu : 'X (zone)'. Harmoniser en phase 2.
  - _Exemple_ : « Attaque de foudre de zone qui fait 14 DÉG et PA-1. Retire 1 point d'Armure aux cibles affectées. »
- **Earth Elemental** → **Élémentaire de Terre** (12 occurrences)
  - _Justification_ : Mécanique vérifiée en jeu : le fétiche INVOQUE un esprit élémentaire (avatar qui se matérialise et combat), pas une décharge. Règle d'objet : 'Fétiche d'Élémentaire de <Terre/Feu/Eau/Air/Toxique> Force <N>'. Cohérent avec ton arbitrage. | Règle figée antérieure.
  - _Exemple_ : « Fétiche d'Élémentaire de Terre Force 6 »
- **Elemental** → **Élémentaire** (26 occurrences)
  - _Justification_ : Mécanique vérifiée en jeu : le fétiche INVOQUE un esprit élémentaire (avatar qui se matérialise et combat), pas une décharge. Règle d'objet : 'Fétiche d'Élémentaire de <Terre/Feu/Eau/Air/Toxique> Force <N>'. Cohérent avec ton arbitrage. | Règle figée antérieure (HawK-EyE). Famille : Élémentaire de Terre/Feu/Eau/Air/Toxiq…
  - _Exemple_ : « Fétiche d'Élémentaire de Terre Force 6 »
- **Fire Elemental** → **Élémentaire de Feu** (12 occurrences)
  - _Justification_ : Mécanique vérifiée en jeu : le fétiche INVOQUE un esprit élémentaire (avatar qui se matérialise et combat), pas une décharge. Règle d'objet : 'Fétiche d'Élémentaire de <Terre/Feu/Eau/Air/Toxique> Force <N>'. Cohérent avec ton arbitrage. | Règle figée antérieure.
  - _Exemple_ : « Fétiche de Feu élémentaire de Force 4 »

### Multi-contexte (autre +items)

- **RNDS** → **tours** (8 occurrences)
  - _Justification_ : Décision arbitrale + confirmé par la traduction officielle SRR : 'Lasts 3 RNDS.' -> 'Dure 3 tours.', 'for 3 RNDS' -> 'pendant 3 tours'. En contexte Shadowrun, RND = rounds (tours de combat), PAS random : aucune confusion possible dans les fiches de capacités. À corriger dans les lignes oranges où RND est resté en angla…
  - _Exemple_ : « Une fois déclenché, vous gagnez +1 PA mais subissez +2 DÉG par attaque. Dure 3 tours. »

### Multi-contexte (autre +scenes)

- **Floor** → **Floor N -> Étage N (libellés) ; floor commun -> sol (contextuel)** (13 occurrences)
  - _Justification_ : Harmoniser avec 'Current Floor -> Étage actuel'. 'Floor 4, Room 405' -> 'Étage 4, chambre 405'.
  - _Exemple_ : « Résidant actuellement à l'étage 4, dans la chambre 405. »

- **Spray and Pray (capacité d'arme Seattle) → « Arroser et prier »** (RÈGLE FIGÉE, 20/12/2026, dossier CAPACITE-ARROSER-ET-PRIER-001) :
  arbitrage final de HawK-EyE (remplace « Tir de suppression », v157) : le vrai tir de suppression est un
  tir d'interdiction qui force l'ennemi à couvert, inexact pour une rafale au petit bonheur qui peut
  toucher les personnages adjacents ; « Arroser et prier » rend le spray/pray de l'original, ton Shadowrun
  assumé. La clé d'État associée suit : « Arroser et prier : touche les cibles adjacentes, mais la précision
  est réduite ». Le « Vaporisateur » de la trad officielle HBS Seattle reste ÉCARTÉ (flacon parfum).
  Les descriptions suivent le français officiel HBS Seattle.
- **Steel Lynx (drone) → « Steel Lynx » conservé EN + classe « drone de combat »** (RÈGLE FIGÉE, 20/12/2026, dossier DRONE-STEEL-LYNX-001) :
  canon SR6 VF : le nom propre reste en anglais même en prose (« Le Steel Lynx ressemble à un tank
  de petite taille », « PACK Steel Lynx », Compagnon du 6e Monde) ; la trad HBS Seattle « Lynx
  d'acier » est NON CANON, à ne jamais utiliser. La classe se dit « drone de combat » (« Steel
  Lynx Combat Drone », « Drones de combat : Steel Lynx »). « Steel Lynx Drone » → « Drone de
  combat Steel Lynx ». La description et le msgid « Steel Lynx » (nom d'objet) restent intacts.
- **« Single Target. One bullet. … » → « Une seule cible. Une seule balle. … »** (CONVENTION FICHES D'ARME, 20/12/2026, dossier CAPACITE-TIR-VISE-DESCRIPTION-001) :
  gabarit des descriptions de capacités d'armes à feu Seattle (Tir visé/Aimed Shot et variantes),
  français officiel HBS Seattle repris tel quel (seattle_mo.tsv l.957-959) ; cf. règle existante
  « Une lame. Une cible unique. » (§2.7) pour le même style de fiche.

- **Augment** → **Améliorer ('Augment: Decking' -> 'Améliorer : Decking' ; 'Augment Cyberware: X' -> 'Améliorer le cyberware : X')** (6 occurrences)
  - _Justification_ : Libellé d'amélioration en jeu ; SR6 FR parle d''augmentations' (cyberware/bioware). Verbe d'interface : 'Améliorer'.
  - _Exemple_ : « Amélioration des compétences: Decking »
- **Cooldown** → **Recharge** (9 occurrences)
  - _Justification_ : Décision arbitrale : 'Cooldown: N' -> 'Recharge: N' (choix court, précédent officiel D&D 5e FR 'Recharge 5-6'. Alternative écartée: 'Temps de recharge', trop long). À harmoniser aussi dans les 13 fiches existantes (dont 4 laissées en anglais et 1 'Délai'). | Règle figée antérieure ; confirmé SRR ('Dure 3 tours').
  - _Exemple_ : « Glory gagne une attaque de mêlée, un coup de lames, suivi par un coup de pied. Perce jusqu'à 2 points d'Armure. Peut faire perdre des PA. Coût: 1 PA. »

### Multi-contexte (chars +autre)

- **Electro** → **Noyau électrique** (7 occurrences)
  - _Justification_ : Fragment du nom de sort ; voir ligne Electro Core.
  - _Exemple_ : « Noyau Electrique II »
- **Electro Core** → **Noyau électrique** (7 occurrences)
  - _Justification_ : Nom de sort/objet 'Electro Core I/II/III' -> 'Noyau électrique I/II/III' ; harmoniser 'Noyau Electrique' (accent).
  - _Exemple_ : « Noyau Electrique II »

### Multi-contexte (chars +scenes)

- **Crew** → **compagnons / équipe** (RÈGLE FIGÉE v91, 08/12/2026)
  - _Justification_ : Terme absent de SR6 VF (qui n'emploie que « équipe » au sens run team) et de la traduction officielle SRR. DÉCISION v91 : les crew members (les PNJ qui vous accompagnent, au Kreuzbasar) se disent **« compagnons »**, terme de jeu vidéo générique et éprouvé (Baldur's Gate, Dragon Age). « Équipe » reste réservé au sens « l'équipe en run / la team » quand le contexte désigne le groupe actif de shadowrunners. ATTENTION selon le contexte : analyser chaque occurrence de « crew » pour trancher compagnons vs équipe.
  - _Conséquence UI_ : « Crew Advancement » → **« Avancement des compagnons »** (remplace « Avancement d'équipage », v90).
  - _Exemple_ : « Avancement des compagnons disponible » ; « vos compagnons continuent d'évoluer »
- **Gear** → **équipement** (6 occurrences)
  - _Justification_ : Standard SR6 FR (catalogue d'équipement).
  - _Exemple_ : « Gain Équipement: Fusil de précision modifié »
- **Shaman** → **chamane** (4 occurrences)
  - _Justification_ : SR6 FR : 'Chamane urbaine' (archétype, Livre de base p.84). Minuscule en texte courant.
  - _Exemple_ : « Tu essaies de rentrer à la maison plus tôt pour le “Wyrm Talk,” chérie? {{GM}}Dietrich. Chaman. Le vétéran de l'équipe. Il lui sourit, ses tatou »
- **Sniper** → **tireur d'élite** (4 occurrences)
  - _Justification_ : Standard ; absent du SRR et de SR6 FR.
  - _Exemple_ : « Gain Équipement: Fusil de précision modifié »

### Dialogues (conversations)

- **lapdog** (insulte, sbire corpo) → **larbin** (RÈGLE FIGÉE, convo Corpo 09/12) : « Ce n'est pas à vous de juger mon intégrité, larbin. » Jamais « chien de poche » (calque). NB : l'occurrence « her lapdog » (dévoué de l'Aile de Feu) reste « toutou », mépris attendri voulu.
- **tie up loose ends** → **faire le ménage** (RÈGLE FIGÉE, convo Enstad 09/12) : écho direct du titre de mission « FAIRE LE MÉNAGE » (LOOSE ENDS). Jamais « régler des détails pendus » (calque).
- **hung out to dry** → **laisser en plan** (RÈGLE FIGÉE, convo Enstad 09/12) : « sa mauvaise info qui m'a laissé en plan ». Jamais « mis en fiche ».
- **No dice** → **Pas question** (RÈGLE FIGÉE, convo Enstad 09/12). Jamais « Pas de dés » (calque).
- **make it worth my while** → **ça en vaudra la peine** (RÈGLE FIGÉE, convo Enstad 09/12) ; le rappel du joueur cite la phrase d'Enstad entre guillemets.
- **fingers in a lot of pies** → **tirer les ficelles de pas mal d'affaires** / **être impliqué dans plein d'affaires** (RÈGLE FIGÉE, signalement HawK-EyE 10/12) : jamais « doigts dans les tartes » (calque rigolo mais littéral, 3 occurrences corrigées : Lucky Strike sur Monika, 2 variantes du conseil sur le notable du kiez, convo 5282c72d).
- **put one's foot down** → **trancher (net) / couper court / imposer sa décision** (RÈGLE FIGÉE, signalement HawK-EyE 10/12) : jamais « mettre le pied à terre » (en FR ça veut dire descendre de cheval/d'un véhicule, pas décider ; occurrence corrigée : Lucky Strike sur Monika, convo 534ea4d3).
- **You don't know me from Adam** → **Vous ne savez rien de moi** (RÈGLE FIGÉE, convo Enstad 09/12). Jamais le calque biblique « me connaissez pas d'Adam ».
- **where I'm coming from** → **de quoi je parle** (RÈGLE FIGÉE, convo Enstad 09/12). Jamais « d'où je parle ».
- **Academic** → **Universitaire** (5 occurrences)
  - _Justification_ : À ARBITRER : sujet de connaissance en dehors de l'étiquette. | Validé HawK-EyE. Sujet de connaissance -> 'Universitaire' ; l'étiquette reste 'Chercheur (Academic)'.
  - _Exemple_ : « {{CC}}Étiquette: Académique{{/CC}} Dr Vauclair, je pense que votre obsession des dragons a pris le dessus au point que vous n'êtes plus capable de mai »
- **Astral Perception** → **perception astrale** (5 occurrences)
  - _Justification_ : Libellé de test des blanches 'Perception Astrale' à harmoniser en minuscules dans le corps de texte ; SR6 FR : Perception astrale. Libellé combiné harmonisé : 7 occurrences « Sorcellerie/Conjuration » dans le PO staging (dossier SORCELLERIE-CONJURATION-001, 20/12/2026).
  - _Exemple_ : « {{CC}}Spellcasting/Conjuring{{/CC}} {{GM}}Utiliser votre perception astrale pour lire l'aura d'Absinthe.{{/GM}} »
- **Awakening** → **Éveil (l'Éveil)** (4 occurrences)
  - _Justification_ : Cohérent avec la règle Awakened -> Éveillés ; 'the Awakening' (2011) -> 'l'Éveil'.
  - _Exemple_ : « Les dragons d'aujourd'hui sont des créatures subtiles, pleines de patience et de ruse. Feuerschwinge ne l'était pas. A son réveil, elle a fait un c »
- **BTHRM** → **SALLE DE BAINS** (5 occurrences)
  - _Justification_ : 5/5 ; libellé de pièce tout-caps (plan de l'immeuble), garder l'acronyme FR.
  - _Exemple_ : « {{GM}}Essayez de remplacer l'ancien fusible de SALLE DE BAINS par CIRCUIT.{{/GM}} »
- **CSMDS** → **SDMIE** (7 occurrences)
  - _Justification_ : 7/7 blanches ; acronyme de la maladie in-game, jamais traduit autrement.
  - _Exemple_ : « UNE MALADIE MYSTÉRIEUSE ATTEINT LE STATUT DE PANDÉMIE 2054-12-10 L'Organisation Mondiale de la Santé vient de publier une déclaration sur une nouv »
- **Demon** → **Titonius Rex (conservé) ; démon (générique, minuscule)** (5 occurrences)
  - _Justification_ : À ARBITRER : blanches utilisent 'Titonius Rex' (démon parodique). | Validé par défaut HawK-EyE (lot 6 propositions). 'Demon Lord' si utilisé -> 'seigneur des démons'.
  - _Exemple_ : « Dommage, parce que je te le dis quand même: Titonius Rex et le père de sa chérie elfique aident un groupe d'elfes a combattre les Jubuthons et ils se »
- **Demon Lord** → **Titonius Rex (conservé) ; démon (générique, minuscule)** (5 occurrences)
  - _Justification_ : À ARBITRER : idem, contexte Titonius Rex. | Validé par défaut HawK-EyE (lot 6 propositions). 'Demon Lord' si utilisé -> 'seigneur des démons'.
  - _Exemple_ : « Dommage, parce que je te le dis quand même: Titonius Rex et le père de sa chérie elfique aident un groupe d'elfes a combattre les Jubuthons et ils se »
- **Diehl Defense** → **Diehl Defense (tel quel)** (6 occurrences)
  - _Justification_ : Corporation allemande réelle (armement) ; nom propre, ne pas traduire. Cohérent avec la règle des germanismes.
  - _Exemple_ : « J'ai, umh... J'ai pensé à Adrian aujourd'hui. Pas comme il était quand il a disparu.... ni comme le légendaire tueur de dragon, ou le grand PDG de Die »
- **East** → **Est (libellé de plan)** (4 occurrences)
  - _Justification_ : Points cardinaux en majuscule si libellé, minuscule en texte.
  - _Exemple_ : « Pendant la Seconde Guerre mondiale, de nombreux tunnels inachevés et des stations le long de la ligne U8 ont été converties en abris de raid aérien, y »
- **England** → **Angleterre** (4 occurrences)
  - _Justification_ : 4/4 cohérentes.
  - _Exemple_ : « Vraiment ? Je veux dire, si t'es à la recherche du fantôme de Robin des bois ou un truc du genre, tu devrais pas être en Angleterre ? Ça me parait »
- **Etiquette Academic** → **Étiquette: Chercheur (Academic)** (5 occurrences)
  - _Justification_ : Règle figée antérieure.
  - _Exemple_ : « {{CC}}Étiquette: Académique{{/CC}} Dr Vauclair, je pense que votre obsession des dragons a pris le dessus au point que vous n'êtes plus capable de mai »
- **Etiquette Security** → **Étiquette: Sécurité** (5 occurrences)
  - _Justification_ : Règle figée antérieure.
  - _Exemple_ : « {{CC}}Étiquette: Sécurité{{/CC}} Ne vous inquiétez pas, je l'ai déjà scanné. Et n'oubliez pas de pointer avant de partir... Vous savez comment le Cent »
- **Etiquette Street** → **Étiquette: Rue** (8 occurrences)
  - _Justification_ : Règle figée antérieure (7 étiquettes).
  - _Exemple_ : « {{CC}}Étiquette: Rue{{/CC}} Pas besoin de parler en code, je ne balancerais rien sur vous. Parlez-moi de ces \"autres options.\" »
- **Executive Wing** → **Aile de la Direction** (11 occurrences)
  - _Justification_ : Règle figée antérieure.
  - _Exemple_ : « Ces produits contrefaits ont été commandés par un investisseur extérieur, et avaient été transférés dans un entrepôt frigorifique dans l'aile des cadr »
- **Firewing** → **Feuerschwinge (harmoniser)** (32 occurrences)
  - _Justification_ : Firewing' est l'alias anglais de la dragonne dans les dialogues EN. RÈGLE : tout 'Firewing' -> 'Feuerschwinge' (cohérence avec la règle germanismes + 351 occ. déjà en Feuerschwinge). BLANCHES avec 'Firewing' -> changements rétroactifs. v106 : harmonisation achevée (23 dernières lignes corrigées, accords au féminin du dragon — « Feuerschwinge était folle et dangereuse », « Feuerschwinge agit seule » —, coquille « Feuershcwinge » réparée, « Grand Dragon légendaire » aux majuscules du titre de lore).
  - _Exemple_ : « {{GM}}Amsel semble interloqué. Il prend un moment avant de répondre.{{/GM}} L’Aile de feu. C'est… inattendu. Pardonnez-moi… Ce nom ramène beauco »
- **Ghost Rat** → **Ghost Rat (tel quel)** (4 occurrences)
  - _Justification_ : À ARBITRER : contrebandiers du SOX ('Ratte fantôme' dans une blanche). | Validé HawK-EyE : pas de traduction officielle SR6/SRR -> garder l'anglais 'Ghost Rat' (jamais 'Ratte fantôme' ni 'Rat fantôme'). Contrebandiers du SOX.
  - _Exemple_ : « Je bavardais une fille qui prétendait être une Ratte fantôme... c'est à dire une contrebandiere qui opère dans le SOX. Elle m'a parlé d'un culte du dr »
- **High Threat Response** → **High Threat Response (tel quel)** (6 occurrences)
  - _Justification_ : À ARBITRER : unité d'élite de Knight Errant, 'équipe High Threat Response'. | Validé HawK-EyE via règle SR6 : aucun équivalent dans les PDFs SR6 FR ni dans SRR -> nom d'unité propre au jeu, gardé en anglais comme Knight Errant. 'l'équipe High Threat Response'.
  - _Exemple_ : « L'installation toute entière est en état d'alerte maximum, $(l.name). J'ai bien peur que l'équipe High Threat Response soit déjà en route vers votre p »
- **Horned God** → **Dieu Cornu** (6 occurrences)
  - _Justification_ : 6/6 blanches cohérentes (culte de Harrow).
  - _Exemple_ : « Pour ceux d'entre nous dans le sanctuaire intérieur, Harrow partagerait plus encore. Il avait un pouvoir tel que je n'avais jamais vu... pas les poing »
- **Inducer** → **inducteur** (5 occurrences)
  - _Justification_ : Fragment de 'Pain Inducer' ; harmoniser avec 'inducteur de douleur'.
  - _Exemple_ : « Ouais, d'accord. Euh, en fait, attends une seconde... J'ai planqué l'inducteur de douleur juste ici. {{GM}}Il agite sa main en direction de la sall »
- **Last Tenant** → **Dernier locataire** (5 occurrences)
  - _Justification_ : Libellé d'inventaire, majuscule.
  - _Exemple_ : « Dernier locataire: Findler-Man. »
- **Lord** → **Dieu** (14 occurrences)
  - _Justification_ : Règle figée antérieure.
  - _Exemple_ : « Mieux vaut se tenir à ceux qui sont perdus, des âmes désespérées qui ont déjà passé des années dans les rues. Les pommés dont personne ne se soucie. »
- **Mr Grinder** → **Grinder (tel quel) / M. Grinder (si vouvoyé)** (19 occurrences)
  - _Justification_ : Personnage : prêteur/violeur du Kiez, rival de la Landenberg Ring. Nom propre conservé (cf. M. Johnson -> 'M.' si vouvoyé).
  - _Exemple_ : « Non, en effet. Bref,. Au final, cela n'a plus d'importance. M. Grinder sera payé, et Plotz va signer le chèque. »
- **Mr Harrow** → **M. Harrow** (4 occurrences)
  - _Justification_ : Nom propre de personnage ; blanches utilisent 'M. Harrow'.
  - _Exemple_ : « Je... euh... c'était de l'audace. S'il vous plait, ne le dites pas à Marta ou à M. Harrow. Je ne veux pas avoir des ennuis. »
- **Mystery Box** → **Boîte mystère** (6 occurrences)
  - _Justification_ : Harmoniser 'Boite Mystère' -> 'Boîte mystère' (accent + casse) en phase 2.
  - _Exemple_ : « {{CC}}Boite Mystère{{/CC}} {{GM}}Lui donner la boîte.{{/GM}} Voici ta boîte mystère, Blitz. Amuse-toi bien. »
- **Night of Rage** → **Nuits de la Rage** (9 occurrences)
  - _Justification_ : Décision arbitrale : terme à considérer EN ENTIER (nom d'événement historique du lore Shadowrun, pas un groupe de mots). 'Night of' seul supprimé du glossaire (artefact de segmentation). Pluriel retenu car l'événement a eu lieu dans de nombreuses villes. Harmonisation rétroactive : 7 lignes validées écrivent 'Nuit de l…
  - _Exemple_ : « Stahl a dépassé les bornes. Son orgueil le ménera à sa perte. Écoutez bien mes paroles. Au cours des prochaines heures, le Policlub Humanis va pren »
- **Norwegian** → **norvégien** (5 occurrences)
  - _Justification_ : Minuscule, comme 'russe' (règle figée antérieure des gentilés).
  - _Exemple_ : « {{GM}}Eiger feuillette la revue, naviguant rapidement parmis les pages pleines de taches de soykaf.{{/GM}} Norvégien, peut-être... Je pense que c'e »
- **Pain Inducer** → **inducteur de douleur** (5 occurrences)
  - _Justification_ : Blanches cohérentes ; harmoniser 'Inducteur de douleur' en phase 2 selon casse UI.
  - _Exemple_ : « Ouais, d'accord. Euh, en fait, attends une seconde... J'ai planqué l'inducteur de douleur juste ici. {{GM}}Il agite sa main en direction de la sall »
- **Play Track** → **Lire la piste** (6 occurrences)
  - _Justification_ : UI du lecteur audio (jukebox du refuge) : 'Lire la piste 1'. Harmoniser 'Lire Piste 1' -> 'Lire la piste 1'.
  - _Exemple_ : « {{GM}}Lire Piste 1.{{/GM}} »
- **Quit** → **Quitter** (4 occurrences)
  - _Justification_ : À ARBITRER : msgid UI 'Quit' (menu). | Validé par défaut HawK-EyE (lot 6 propositions).
  - _Exemple_ : « Arrête de te retenir, chef. Appuie de suite sur le bouton Nous ne devons pas lui donner l'occasion de se sauver. »
- **Robin Hood** → **Robin des bois** (7 occurrences)
  - _Justification_ : 7/7 blanches cohérentes.
  - _Exemple_ : « Tu veux dire Rabengeister ? Les corbeaux fantômes ? Ça sonne comme un conte pour enfant. Tu aurais eu plus de chance en cherchant un Robin des bois »
- **Russian** → **russe (minuscule : mafia russe, les Russes, République russe)** (~18 occurrences)
  - _Justification_ : Décision arbitrale : le R majuscule n'est que la convention anglaise. En français, l'adjectif de nationalité prend la minuscule ('la mafia russe', 'l'ingénierie russe'), le nom substantivé reste 'les Russes'. Déjà quasi unanime dans les lignes validées.
- **Syndicate** → **syndicat** (4 occurrences)
  - _Justification_ : CONFIRMÉ SRR : 'un labo du syndicat Yakuza'.
  - _Exemple_ : « {{GM}}Eiger l'ignore. Son regard reste fixé sur le livre.{{/GM}} Ce n'est peut-être rien. Ou ça pourrait signifier qu'il est à nouveau de mèche ave »
- **talismongeur** → **marchand de talismans** (4 occurrences, harmonisées v106)
  - _Justification_ : terme canon SR6 VF (« marchand de talismans », attesté dans le corpus : « Le chaman rat Skeev a un marchand de talismans comme… », « à un marchand de talismans pour leur dégoter du cybe-… ») ; le calque « talismongeur » n'existe pas en français. v106 : harmonisation rétroactive des 4 lignes restantes, dont le libellé de scène « La boutique du marchand de talismans » (a3_haven.srt) et « le marchand de talismans, Aljernon ».
  - _Exemple_ : « Y a-t-il un marchand de talismans correct dans le coin ? »
- **Tenant** → **locataire** (7 occurrences)
  - _Justification_ : 7/7 blanches cohérentes ; majuscule si étiquette d'inventaire ('Dernier locataire').
  - _Exemple_ : « Dernier locataire: Findler-Man. »
- **Wednesday** → **mercredi** (4 occurrences)
  - _Justification_ : Standard.
  - _Exemple_ : « \"Mercredi.\" »

### Multi-contexte (convos + scenes)

- **Decking (libellé de test) - règle dérivée** → **Decking (gardé en anglais dans les libellés {{CC}}Decking: N{{/CC}})** (80+ occurrences)
  - _Justification_ : Les blanches et le SRR officiel gardent 'Decking' en anglais (36x dans SRR). Ne jamais traduire le libellé de compétence ; traduire en revanche le verbe d'action qui suit (Hacker/Déverrouiller/Forcer/Pirater, connotation numérique).
  - _Exemple_ : « {{CC}}Decking: 3{{/CC}} {{GM}}Hacker la serrure.{{/GM}} »
- **Feuerschwinge (dragonne antagoniste)** → **Feuerschwinge (invariable, nom propre allemand, jamais traduit)** (351 occurrences)
  - _Justification_ : Nom propre de la dragonne antagoniste de Dragonfall ('Aile de Feu'). Gardé en allemand, majuscule, jamais traduit ni francisé. 351 occurrences, majoritairement dans les lignes validées.
  - _Exemple_ : « Feuerschwinge s'est réveillée en 2012. »
- **Germanismes : Kreuzbasar / Kesselhaus / Altstadt / Adenauerplatz / Torstraße / Alexanderplatz / Schöneberg / Kreuzberg /…** → **Garder tous les termes allemands tels quels (lieux, rues, noms de famille)** (~700 (Kreuzbasar 536, Kesselhaus 26, Alt… occurrences)
  - _Justification_ : Validé HawK-EyE 29/11/2026. Kreuzbasar, Kesselhaus, Altstadt, Adenauerplatz, Torstraße, Alexanderplatz, Schöneberg, Kreuzberg, Harfeld + noms Landenberg, Stromberg, Haushofer, Heimerich, Neumann : jamais traduits. Source croisée Streetpedia SR6 FR : Saeder-Krupp, Neu-Essen, AG Chemie conservés par la trad officielle BBE.…
  - _Exemple_ : « Tu vas au Kreuzbasar ? Passe par l'Altstadt. »
- **Herr <Nom> (Herr Schmidt 84, Herr Fuchs 46, Herr Amsel 41, Herr Zapp 16, Herr Brackhaus 2...)** → **Garder 'Herr <Nom>' tel quel (couleur locale allemande)** (~200 occurrences)
  - _Justification_ : Validé HawK-EyE 29/11/2026 : 'Herr' équivalent de Monsieur, conservé pour la couleur locale. Faute à harmoniser phase 2 : 'Herr Shmidt' (2) -> 'Herr Schmidt'. Streetpedia SR6 FR confirme 'Hans Brackhaus' (alias de recruteur de Saeder-Krupp, jamais traduit).
  - _Exemple_ : « Herr Brackhaus a un travail pour vous. »
- **Magie : Spellcasting / Conjuring / Spell (famille)** → **Spellcasting -> Sorcellerie | Conjuring -> Conjuration | Spell -> sortilège | libellé combiné : 'Sorcellerie/Conjuration'** (~25 (libellés de tests combinés + fiches… occurrences)
  - _Justification_ : ARBITRAGE FINAL HawK-EyE (SR6) : décision suite aux PDFs SR6 FR officiels. Les MAGES lancent des SORTILÈGES via Sorcellerie (SR6 renomme Sorcery), les conjurateurs Invoquent des esprits via Conjuration (actions 'Lancer un sort', 'Invoquer un esprit', 'Bannissement'). L'ancienne proposition SR5 (Incantation/Invocation) es…
  - _Exemple_ : « {{CC}}Incantation/Invocation{{/CC}} {{GM}}Utiliser votre Perception Astrale pour lire l'aura...{{/GM}} »

### Multi-contexte (convos +autre)

- **Attack** → **Attaquer (verbe de choix de dialogue)** (33 occurrences)
  - _Justification_ : Choix d'action 'Attack X' -> 'Attaquer X'. Traduction standard.
  - _Exemple_ : « {{CC}}Rapidité: $(story.Global_Skillcheck_Hard){{/CC}} {{GM}}Attaquez-le avant qu'il ne puisse terminer.{{/GM}} »
- **Override** → **Nominal : Neutralisation ; verbe : contextuel (Désactiver/Forcer/Hacker)** (12 occurrences)
  - _Justification_ : Rattaché à la règle Decking/Override du tour précédent. SRR : 'BTL Override' -> 'Neutralisation du BTL'.
  - _Exemple_ : « {{CC}}Decking: 3{{/CC}} {{GM}}Hacker la serrure.{{/GM}} »

### Multi-contexte (convos +chars)

- **Dragonslayer** → **Tueur de dragons (esprit mentor) / tueur de dragons (commun)** (7 occurrences)
  - _Justification_ : CONFIRMÉ SR6 FR (Livre de base p.171, esprits mentors). 'Dragonslayer's Favor' -> 'Faveur du Tueur de dragons'. Aljernon = chamane de cet esprit mentor.
  - _Exemple_ : « {{GM}}Dietrich jette un œil par dessus son épaule. Vous regardant dans les yeux.{{/GM}} Merci pour ça, boss. Mon neveu est en sécurité, je te dois »
- **Razor-clawed** → **griffes acérées** (4 occurrences)
  - _Justification_ : Proposition : 'griffes acérées' (description de créature, à arbitrer en contexte). | Validé par défaut HawK-EyE (lot 6 propositions).
  - _Exemple_ : « Du gâteau ou pas, on devrait faire gaffe. {{GM}}Glory. Une samourai des rues armée de griffes cybernétiques. Sa voix est froide et neutre, son expr »

### Multi-contexte (convos +items)

- **Corporate** → **Etiquette: Corporate' -> 'Étiquette: Corporation' ; adjectif -> 'corporatiste'** (8 occurrences)
  - _Justification_ : L'étiquette suit la liste figée des 7 étiquettes. Adjectif/nom générique : 'corporate' -> 'corporatiste' (une ère corporatiste, une équipe corporatiste) ; 'Corporation' pour l'entité.
  - _Exemple_ : « Une vieux drone planeur d'entreprise sur lequel on a ajouté une amélioration d'arme. »
- **Data** → **données ; Paydata -> Données de paiement** (14 occurrences)
  - _Justification_ : CONFIRMÉ SRR : '{{CC}}Paydata{{/CC}}' -> '{{CC}}Données de paiement{{/CC}}'. Libellés 'X Data' -> 'Données X'.
  - _Exemple_ : « Données de valeur: Recherches en chimie »
- **Scandinavian** → **scandinave** (4 occurrences)
  - _Justification_ : Minuscule, même règle que les gentilés.
  - _Exemple_ : « Les pages sont remplies à craquer de texte manuscrit. Vous ne reconnaissez pas la langue, mais à en juger par les marques d'accent, vous devinez que c »

### Multi-contexte (convos +scenes)

- **Awakened** → **Éveillés / Éveillé (adj.)** (7 occurrences)
  - _Justification_ : CONFIRMÉ SRR : 'ceux qui sont Éveillés au plan astral'. Le phénomène : 'l'Éveil' (blanches : 'les premières années de l'Éveil').
  - _Exemple_ : « Les premières années de l'Eveil ont été traumatisantes, Eiger. Pas seulement au niveau national, mais à l'échelle mondiale aussi. De nouvelles espè »
- **Aztechnology** → **Aztechnology (tel quel)** (32 occurrences)
  - _Justification_ : Streetpedia SR6 FR confirme l'orthographe sans accent. Nom de méga-corporation, jamais traduit ; argot : 'Azzies'.
  - _Exemple_ : « Mot de passe administrateur d'Aztechnologie »
- **Company Man** → **l'Agent (nom d'affichage) / l'agent corporatiste (narration {{GM}})** (7 occurrences)
  - _Justification_ : À ARBITRER : occurrences = Herr Fuchs (agent Saeder-Krupp). | CONTEXTE VÉRIFIÉ (PO) : c'est le nom du PNJ agent de Herr Fuchs (mission labo pharma, scene a2_pharma). Nom d'affichage blanche : 'Employé'. Narrations blanches : 'le Corpo' ou 'le Company Man' (non traduit). Ton neutre/respectueux, concept Shadowrun classiq…
  - _Exemple_ : « Herr Fuchs nous a envoyé pour vous contrôler. Compte tenu de ses récents problèmes avec les shadowrunners, cela ne devrait pas être une surprise. { »
- **Dr Adrian** → **Dr Adrian Vauclair (tel quel)** (11 occurrences)
  - _Justification_ : Fragment du nom ; harmoniser sur le nom complet.
  - _Exemple_ : « Finalement, l’Aile de feu a été abattue par le docteur Adrian Vauclair. Enfin - avec l'aide de la Luftwaffe, bien sûr. Mais c'est bien les armes expér »
- **Dr Adrian Vauclair** → **Dr Adrian Vauclair (tel quel)** (10 occurrences)
  - _Justification_ : Personnage central (frère d'Adrian... en fait le Dr Adrian Vauclair = adversaire, cf. Siegfried berlinois). 'Dr' conservé en français standard.
  - _Exemple_ : « Finalement, l’Aile de feu a été abattue par le docteur Adrian Vauclair. Enfin - avec l'aide de la Luftwaffe, bien sûr. Mais c'est bien les armes expér »
- **Dr Ezkibel** → **Dr Ezkibel (tel quel)** (5 occurrences)
  - _Justification_ : Personnage (médecin du Kreuzbasar).
  - _Exemple_ : « Permettez-moi de vous interrompre. C'est $(s.name), Dr. Ezkibel. »
- **Flux State** → **Flux State (invariable, sans trait d'union ; 'le Flux State de Berlin')** (9 occurrences)
  - _Justification_ : Validé HawK-EyE : garder 'Flux State' tel quel, comme la Streetpedia SR6 FR officielle (p.14 : 'l'ancien Flux State de Berlin'). Berlin 2054 dans Dragonfall est en plein Flux State. Harmoniser 'Flux-State' (avec trait d'union) vers 'Flux State'.
  - _Exemple_ : « Mais Monika, elle aurait tout fait pour sa Cause. N'importe quoi pour le Flux State. {{GM}}Il soupire.{{/GM}} Winters a juré que les données qu' »
- **Flux-State** → **Flux State (invariable, sans trait d'union ; 'le Flux State de Berlin')** (4 occurrences)
  - _Justification_ : Validé HawK-EyE : garder 'Flux State' tel quel, comme la Streetpedia SR6 FR officielle (p.14 : 'l'ancien Flux State de Berlin'). Berlin 2054 dans Dragonfall est en plein Flux State. Harmoniser 'Flux-State' (avec trait d'union) vers 'Flux State'.
  - _Exemple_ : « Nous sommes en 2054. La promesse d'anonymat et de grande opportunité vous attire dans la ville libre de Berlin: le Flux-State, une grande expérience d »
- **Magic** → **magie** (4 occurrences)
  - _Justification_ : Standard ; l'attribut 'Magic' en majuscule dans les fiches si la VO le capitalise.
  - _Exemple_ : « {{CC}}Pouvoir d'adepte: Résistance Magique{{/CC}} {{GM}}Concentrez votre Chi afin de détourner les sorts.{{/GM}} »
- **Power** → **Pouvoir d'adepte ('Adept Power: X' -> 'Pouvoir d'adepte : X')** (10 occurrences)
  - _Justification_ : CONFIRMÉ SR6 FR : section 'Pouvoirs d'adepte' (Livre de base p.159). Ne pas confondre avec l'alimentation électrique (contexte : 'power coupling' -> 'couplage électrique', traduction contextuelle).
  - _Exemple_ : « {{CC}}Pouvoir d'adepte: Résistance Magique{{/CC}} {{GM}}Concentrez votre Chi afin de détourner les sorts.{{/GM}} »
- **Shutdown** → **Arrêt (nom) ; verbe : Désactiver/Couper (contextuel)** (4 occurrences)
  - _Justification_ : Objectifs de mission : 'Shutdown Building Security' -> 'Arrêt de la sécurité du bâtiment' ; 'Emergency AI Shutdown And Purge' -> 'Arrêt d'urgence et purge de l'IA' (harmoniser avec ces libellés en phase 2).
  - _Exemple_ : « Vous tournez plusieurs pages contenant des procédures de confinement, ainsi que des directives indiquant quand utiliser chaque procédure. Enfin vou »
- **South** → **Sud (libellé de plan)** (4 occurrences)
  - _Justification_ : Idem.
  - _Exemple_ : « >> Redémarrage de la pompe... Terminé. Vérification du débit d'eau de la turbine Sud... ECHEC. La turbine sud a été désactivée. Le débit constan »

### Objets et équipement

- **Outfit** → **tenue** (6 occurrences)
  - _Justification_ : Contextuel ; dans les fiches : 'tenue/équipement'.
  - _Exemple_ : « Vêtement de Okano »

### Multi-contexte (maps +scenes)

- **Laboratory** → **laboratoire** (4 occurrences)
  - _Justification_ : Standard ; 'Laboratory Atrium' -> 'Atrium du laboratoire'.
  - _Exemple_ : « Observation du laboratoire »

### Scènes et descriptions

- **Door Panel** → **Panneau de porte** (4 occurrences)
  - _Justification_ : Proposition : 'Panneau de porte' (libellé d'interaction). | Validé par défaut HawK-EyE (lot 6 propositions).
  - _Exemple_ : « Panneau de porte d'Humanis »
- **Enforcer** → **Agent (de Knight Errant / du Kiez / Rammbock)** (11 occurrences)
  - _Justification_ : CONFIRMÉ SRR : 'Lonestar Enforcer' -> 'Agent de Lone Star'. Archétype d'ennemi.
  - _Exemple_ : « Exécuteur Knight Errant »
- **Locate** → **Localiser (objectif de mission)** (4 occurrences)
  - _Justification_ : Locate X' -> 'Localiser X'.
  - _Exemple_ : « Localiser l'ingénieur »
- **Male** → **Homme (libellé)** (4 occurrences)
  - _Justification_ : Libellé de sélection de personnage.
  - _Exemple_ : « Présentateur de journaux »
- **Paramilitary** → **paramilitaire** (9 occurrences)
  - _Justification_ : Blanches : 'Garde paramilitaire' ; adjectif/nom standard.
  - _Exemple_ : « Garde paramilitaire »
- **Paramilitary Security** → **sécurité paramilitaire** (5 occurrences)
  - _Justification_ : Combinaison des deux règles.
  - _Exemple_ : « Sécurité paramilitaire »
- **Security Camera** → **Caméra de sécurité** (15 occurrences)
  - _Justification_ : Règle figée antérieure.
  - _Exemple_ : « Caméra de sécurité »

### Multi-contexte (scenes +chars)

- **Shrine Spirit** → **esprit du sanctuaire** (4 occurrences)
  - _Justification_ : À ARBITRER : contexte culte/pèlerinage. | Validé par défaut HawK-EyE (lot 6 propositions).
  - _Exemple_ : « {{GM}}Elle plonge son doigt de nouveau dans le baume et le dépose sur votre front. La pommade est à la fois fraîche et grasse sur votre peau.{{/GM}} »


### RÈGLES FIGÉES moteur & matrice (13/12/2026, architecture plugin v4)

> Origine : TRADFR_table.tsv (contenu moteur hors PO). Convention d'articulation :
> toute entrée de table qui est un ARBITRAGE se consigne ici ; la table exécute,
> le glossaire décide. Ces règles s'appliquent AUSSI au PO (dialogues qui
> mentionneraient ces termes).

- **Overwatch** → **Vigilance** (convention jeu-vidéo établie pour la mécanique, XCOM ; le PO doit dire « vigilance » si un dialogue l'évoque).
- **Mark Target N** → **Marquer la cible N** (rang en chiffre ARABE ; l'action matrice decker).
- **Heal Wound I/II/III** → **Guérison I/II/III** (sort de base du grimoire ; rang ROMAIN, comme les buffs Aim → Visée).
- **Programmes de deck, « Lvl N »** → **« niv. N »** (Erosion → Érosion ; Medic → Médic ; Blaster et Suppression inchangés — mêmes mots en FR).
- **ESP** : conservé tel quel (sigle), « Expert System Program » → « programme système expert ».
- **Assassin Program** → **Programme Assassin** ; **Assassinate** → **Assassinat** (programme ESP matrice).
- **Datastore** → **Banque de données** (label de nœud matrice moteur).
- **IP (matrix)** → **PI** (points d'intégrité) ; **IC** → **CI** (mesures énoncées « CI » dans les descriptions de programmes).
- **Basic Matrix Attack** → **Attaque matricielle basique** (mode d'attaque decker).
- **Game Difficulty: Normal/Easy/Hard/Very Hard** → **Difficulté du jeu : Normal/Facile/Difficile/Très difficile** (chaîne composée, la valeur de difficulté reste le terme HBS).
- Règles de CLÉS (technique, cf. WORKFLOW §3.P) : variantes exactes (rang, point final, composé) = plusieurs entrées de table ; arbitrage de TERME = ici.

## 4. Faux positifs validés (cohérents, pas de règle active)

- **CEO** → PDG — Décision arbitrale : les 9 occurrences (8 validées + 1 fuzzy) sont toutes traduites 'PDG', sans exception. Les candidats 'dragon'/'Lofwyr'/'Diehl' étaient des co-occurrences (Lofwyr = PDG-dragon de Saeder-Krupp dans le lore), pas des traductions. Fau…

## 5. Registres PNJ (tutoiement / vouvoiement, action V · VOIEMENT)

Règle transversale : la NARRATION reste toujours au « vous » (y compris les didascalies GM). Seul le registre PNJ ↔ joueur compte. La majorité des répliques du PNJ fait foi comme HYPOTHÈSE ; la décision de HawK-EyE sur le registre voulu tranche toujours. Application : action V · VOIEMENT du WORKFLOW, outil OUTIL_voiement.py v1.0 (bidirectionnel tu ↔ vous, émet un lot OUTIL_lot, liste MANUEL pour les cas non convertibles).

- Lucky Strike (convo 534ea4d3) : TUTOIE le joueur.
- Gunari Mettbach (convo 523b9421) : TUTOIE le joueur. (Vouvoiement d'origine inversé le 10/12 à la demande de HawK-EyE : registre voulu = tu, marchand de la rue familier. 42 entrées converties, narration {{GM}} maintenue au vous.)
- Kami (convo 5282c72d, gamine espionne du Kreuzbasar) : TUTOIE le joueur, et LE JOUEUR LA TUTOIE (règle du 10/12 : PNJ enfant = tutoiement dans les deux sens ; 25 répliques joueur converties, suite 117).
- Règle du 10/12 (suite 117) : le voiement se vérifie CROISÉ, pas seulement PNJ → joueur. Décision HawK-EyE (10/12, suite 117) : « patron » en apostrophe au joueur reste TEL QUEL partout (~150 lignes, Dietrich etc., équivalent VO de « boss », convention acceptée) ; pas d'harmonisation en « chef »/« chummer ». La seule « patronne » apostrophant directement le joueur (Kami) est devenue « chef » ; les « patronne » désignant un PNJ précis comme Monika restent légitimes.

## 6. Artefacts exclus (ne pas réintroduire)

Faux termes issus du découpage statistique (mots courants, fragments de phrase, débuts de dialogue). Consignés pour mémoire :

- About
- Accepted
- Add
- AI
- ALL
- Allow
- AM
- AND
- Apparently the
- ARE
- Ask
- AT
- Back
- Bad
- Bauer Recreational
- BE
- Believe
- Berlin The
- Besides
- Beyond
- Blitz You
- Call
- Calls
- CAN
- Clear
- Clear the Area
- Close
- Control
- Cost AP Cooldown
- Cut
- Damn
- Decking Override
- DIE
- Disengage
- DO
- DON'T
- DOWN
- Drop
- Earth Elemental The
- Easy
- Fair
- Finally
- Find
- Fire
- Fire Elemental The
- FOR
- Free
- FROM
- Get
- Getting
- Ghosts of
- Ghosts of the
- Give
- Glory You
- Go
- Going
- Good
- Hand
- Hang
- HAVE
- Heart of Feuerstelle
- Hell
- Help
- High Threat
- Hit
- Hold
- Hood
- Horned
- Hotel Registration
- Hotel Registration Security
- HP
- HRServ Hotel Registration
- Huh
- IN
- Investigate
- IT
- Jack
- James'
- Keep
- KEEP
- Keep the
- Kill
- Knock
- Know
- Lasts
- Lasts RNDS
- Lay
- Leave
- Let
- Listen
- Little
- Living
- Locate the
- Log
- Look
- Looking
- Make
- Makes
- Man
- ME
- Meanwhile
- MINE
- Monika-image
- More
- Move
- Must Survive
- MY
- Neumann Bliss
- New
- NEXT
- Nice
- Nicely
- NOT
- Note
- OF
- Oh God
- Okay
- Old
- Oops
- OR
- Other
- OUT
- Pick
- Pretty
- Pride
- Put
- Reach
- Recreational
- Registration
- Registration Security
- Registration Security Services
- Remember
- Response
- Return
- Right
- Rules of
- Rules of Living
- Run
- Safe
- Say
- Schröder Cram
- Search
- Search the
- Security Services
- See
- Show
- Shut
- Some
- Son
- Son of
- Sorry My
- Sounds
- Step
- Still
- Stop
- Such
- Suddenly
- Take
- TAKE
- Take the
- Taken
- Talk
- Tank
- Tell
- Test
- THAT
- THE
- THEY
- Think
- THIS
- Threat Response
- Threat Response Team
- TO
- Trithemius'
- Turn
- Um
- Until
- UP
- Use
- Use Astral
- Use Astral Perception
- Use the
- Vent
- Wait
- Walk
- Watch
- Way
- Well Um
- Whatcha
- Whatever
- WHEN
- Which
- While
- WHO
- Whoever
- WILL
- WITH
- Within
- Without
- Wow
- Wrong
- Y-you
- Yep
- YOU
- YOUR

## 7. Sources

- Terminologie officielle : Shadowrun 6e édition en français (Black Book Éditions) — livre de base, extensions et Aides de Jeu.
- Traduction officielle VF de Shadowrun Returns pour les termes propres aux jeux.
- Toute décision de ce glossaire prime en cas de divergence avec une source externe non officielle.

## Étiquettes de création (arbitrage 13/12/2026, HawK-EyE + corpus SR6)

- **Academic → Académique** : le libellé HBS « Recherche » (celui de la traduction SRR officielle) est écarté.
  Notre PO dit « Étiquette : Académique » depuis la v124 (11 occurrences) ; l'UI s'aligne sur lui.
  Sources : SR6 LB emploi direct « académique » ; hiérarchie doctrine 6 (SR6 > SRR officiel).
- **Street → Gamin des Rues** : le libellé officiel SRR « Rue » (13 occurrences dans le PO de campagne)
  est jugé trop plat. « Gamin des Rues » = bloc de PNJ officiel du livre de base SR6 VF (« Gamin des Rues (R1/L4) ») et idiom sémantique du Compagnon (« le gamin des rues qui déniche toujours des informations »). Premier essai « Chummer des rues » écarté (chummer = « pote », trop faible sémantiquement). L.argot canon chummer reste défini au glossaire du livre de base SR6 VF
  (« chum, chummer — n. ami·e, au sens "pote", "gros", "srab" ») et employé tel quel dans le Compagnon.
  L'idiome de culture de rue = « des rues » (doc des rues, samouraï des rues — Streetpedia, Compagnon, 30 Nuits).
- **Harmonisation PO** (porte de fin de session) : « Étiquette : Rue » → « Étiquette : Gamin des Rues »
  (12 lignes à passer dans le PO de campagne au prochain déploiement, crible d'usage).
- Les autres étiquettes (Corporation, Sécurité, Bande, Mondanité, Shadowrunner) : conformes, inchangées.

## Les Ombres (arbitrage 13/12 nuit, HawK-EyE)

- **Streets → Les Ombres** pour LA sortie de la Planque (contextuel `prop:HomeExitDoor`,
  v0.9.9) ; toutes les autres sorties du hub → Kreuzbasar (globale).
- Majuscule à Ombres (et à Les en tête d'étiquette) : le mot désigne le lieu-monde,
  pas l'obscurité ordinaire.
- Précédent canon interne : le PO de campagne emploie déjà « dans les Ombres »
  (réplique d'Eiger, conversation KSK) — l'étiquette de la porte rejoint le lexique
  des dialogues.
- Mécanisme : contexte PAR PROP (propID lu au survol via GetInteractableName),
  le premier usage du format 3 colonnes prop:.

## Persona / Avatar matriciel (arbitrage canon 13/12 nuit, HawK-EyE)

- **Canon SR6 VF** : « persona » reste en anglais — terme technique de Matrice,
  comme decker, IC, commlink (politique constante des éditions françaises).
- **Témoignage canon** : ShadowWiki FR — « un avatar personnalisable, un persona » :
  « avatar » = le mot français naturel, « persona » = le terme technique.
- **Table** : `Persona → Persona` (conservé, canon). Étiquettes d'équipage en
  Matrice = **« Persona de Monika/Dietrich/Eiger/Glory/Blitz »** (choix final
  HawK-EyE 13/12 nuit — canon pur ; l'historique « Avatar de X » = rendu français
  légitime mais écarté), suite 207.
- Ne JAMAIS traduire persona par « personnalité » (la ligne 84 « Personnalité →
  Persona » = le libellé UI du jeu renvoyant au terme canon).

## Rattrapage systématique (13/12, principe 0) — termes de la nuit non consignés

- **Full Auto / Full Auto Fire → Tir automatique** (harmonisé x3 : la famille
  entière dit la même voix). DISTINCTION RÈGLE : BF (Burst Fire) = « Tir en
  rafale » (rafales limitées par sélecteur), FA = « Tir automatique »
  (automatisme complet). « Rafales » = les actions, « Tir Auto » = le mode —
  les deux cohabitent sans se confondre (SR4A/SR6).
- **Paydata → Données de valeur** (7 entrées harmonisées). Le wiki officiel
  qualifie paydata de slang ; l'ère bytes avait elle-même trouvé « Donnée de
  valeur » une fois puis l'avait abandonnée — restaurée et généralisée.
  Jamais « données de paiement » (carte bancaire).
- **Weapon Specialist → Spécialiste en armes** (attestation corpus : «
  spécialiste en armes lourdes », Anarchy). Famille classes vérifiée
  complète : Street Samurai/Decker/Mage/Shaman/Rigger/Physical Adept
  couverts d'office, WS était le trou unique.
- **Kept → Conservés** (écran VENDRE) : LOCALISATION MOTEUR DE HBS (pas dans
  nos fichiers) — section « objets gardés, pas à vendre ». Ne pas confondre
  avec « équipé ». Overrider possible via la table si arbitrage un jour.
- **Évacuation médicale** : canon SR6 attesté (« services d'évacuation
  médicale tels que DocWagon », Seattle Cité d'Émeraude). Déjà correct.
- **perdre pied** = « out of her depth » (PO Amsel) : idiome miroir exact
  (nage, mêmes deux sens). Leçon : chercher l'ÉQUIVALENT idiomatique, pas la
  traduction littérale (« dépasse ses moyens » = tiède).
- **.cvf.bytes** : fichiers de progression d'équipage (38) — titres de
  spécialisation (Huntress → Chasseresse). VIVENT DANS LE PACK, hors PO/MO/
  table : à re-vérifier après chaque redéploiement de pack (régression
  documentée : les EN ont écrasé les FR). Outil : cvf_bonus.py + JSON v92.

- **Overload → Court-circuiter** (objectif Bloodline, a2_aztechnologyraid_s2)
  : arbitrage corpus 13/12 — « surcharger » attesté uniquement aux sens
  hospitaliers/magiques/état-véhicule dans le SR6 VF ; « court-circuiter »
  attesté 5+ fois, dont un sabotage (« la court-circuiter grâce à l'eau »,
  Écran MJ). Pour une machine qu'on sabote : court-circuiter, faire sauter ;
  « flancher » = 0 attestation. PO + table corrigés.

- **High Threat Response Team → Équipe d'intervention** (canon corpus, 13/12) :
  8 attestations dans 7 livres SR6 VF (« équipe d'intervention rapide »,
  « équipe d'intervention est en route ! Cassez-vous ! », Bazar de l'Hexagone).
  LEÏON DE TRADUCTION : la VO ne glosait pas (« keeps a High Threat Response
  Team on-site ») — l'ancienne traduction didactique (« une équipe
  d'intervention contre les menaces élevées, ou High Threat Response Team »)
  a été simplifiée au canon : le terme courant suffit, le contexte porte la
  menace. Règle : quand un terme a une attestation canon, pas de glose
  didactique dans le dialogue — sauf si la VO même explique.

- **Overload (réseau électrique, action matricielle) → Faire disjoncter**
  (13/12, canon corpus) : attestations « faire disjoncter tout l'immeuble »
  (Compagnon du 6e Monde), « les systèmes électriques disjonctent » (SR6
  Livre de base). 8 occurrences corrigées PO + 7 clés à chaud en table.
  Harmonisation : le générateur de Bloodline = « court-circuiter » ; le
  réseau électrique = « faire disjoncter » ; les deux = l'électrique qui
  lâche, chacun son verbe canon.

- **LEÇON DE MÉTHODE (13/12, frontière table/PO)** : les corrections de
  dialogue (perdre pied ×2, HTRT, faire disjoncter ×8, court-circuiter)
  sont AU PO MAÎTRE uniquement — les injections à chaud en table ont été
  purgées le jour même. Règle d'or consignée au WORKFLOW : clé msgid PO
  existante = PO seulement ; la table = ce que le PO ne peut pas servir.
  Après FIX-PO : déploiement action E + relance du jeu, pas de racourci.

- **Paydata — COMPLÉTION 13/12 (leçon d'audit)** : ma correction du soir
  (« Données de valeur ») n'était allée qu'en table ; l'OUTIL_audit_table_po
  l'a révélée : le PO disait encore « données de paiement ». Rattrapé :
  6 étiquettes + 1 singulier + 5 mentions de dialogue = le terme parle
  d'une seule voix PARTOUT (doctrine 5 aux deux échelles). MORALE : une
  correction doit couvrir sa clé TOUS les étages où elle vit — l'audit
  croisé est le filet qui rattrape les oublis.

- **Heat (être recherché par la sécurité) → ÊTRE GRILLÉ** (digression 13/12,
  attente de rencontre en jeu) : le corpus SR6 VF n'atteste JAMAIS « chaleur »
  au sens d'être repéré/recherché (que l'infrarouge littéral) ; l'argot des
  livres = « griller » (« risquer de griller ses petits camarades », Anarchy ;
  « en griller d'autres temporairement »). Rendu à venir : « je suis grillé »,
  « ça va nous griller », pas de « chaleur » métaphorique.

- **"Everything screams money" → « respire l'argent »** (synopsis Bloodline,
  13/12) : « crie argent » = calque de l'anglais ; le français dit
  « respirer » pour ce qu'un lieu dégage (« elle respire le changement »,
  Seattle Cité d'Émeraude — corpus attesté). Registre : narration descriptive
  de scène. LEÇON D'INTERPRÉTATION : un synopsis de mission = PO-EDIT
  d'emblée (SceneDef:scene_synopsis au PO), aucune hésitation à avoir.

- **High Threat Response — HARMONISATION COMPLÈTE (13/12, 2e passe)** : deux
  msgstr résiduels « équipe High Threat Response » (alerte Amsel + alarme
  Knight Errant) corrigés vers « équipe d'intervention ». Bilan PO :
  10 msgstr disent « équipe d'intervention », 0 résidu anglais. LEÇON :
  quand un terme canon est adopté, la passe d'HARMONISATION doit balayer
  les msgstr AUSSI (pas seulement les msgid) — le résidu vivait dans des
  variantes de formulation que le fix initial n'avait pas touchées.

- **HUD « High Threat Response Team Arrival: N turns » → « Arrivée de
  l'équipe d'intervention : N tours »** (TABLE-FIX, 13/12) : chaîne de
  scène srt (a2_aztechnologyraid_s2/s3), NON-PO, composée au vol
  (préfixe "Arrival: " + compteur + " turns") ; le puits voit la ligne
  composée et le plugin = match EXACT (TryGetValue + repli casse) ->
  26 clés posées (N=1..25 + singulier "1 turn"). LEÇON : les compteurs
  dynamiques = une clé par valeur ; inspecter le srt pour la plage.

- **LEÇON D'ARCHITECTURE (13/12, synopsis Bloodline)** : le scene_synopsis
  existe AU PO (msgid SceneDef:scene_synopsis) MAIS s'affiche par le chemin
  srt f4 blob → hook setupLoadScreenData → TABLE. Un msgid PO présent ne
  prouve pas le chemin d'affichage ! Pour les écrans de chargement :
  corriger le PO (la source) ET poser la clé table (l'affichage), avec les
  \\n LITTÉRAUX et l'entrée monoligne, format des écrans existants (cf.
  « The Kreuzbasar… »). Double étage par nature.

- **Noms de nœuds matriciels (TABLE-FIX, 13/12)** : les labels de la matrice
  vivent dans le .srm (données de carte), PAS au PO -> table via le puits.
  Style : les interactions = verbes (« Hack Node -> Pirater le nœud »),
  les noms = « Commande de X » / « Nœud de commande de X » / « Caméra de
  sécurité ». Posés : Secure Door Control, Elevator Control, Main Floor
  Door Control Node, Camera Control Node, Security Camera (5, aztech raid).
  MÉTHODE : inventaire du srm par regex de suffixes (Control|Node|Terminal|
  Camera|Alarm) + croisement table -> les manquants d'un coup, pas un par
  capture.

- **Piège de la sous-chaîne (13/12, Secure Door Controls)** : le srm de
  a2_aztechnologyraid_s2 porte le PLURIEL « Secure Door Controls » — le
  singulier posé d'abord ne matchait pas (le grep initial avait matché la
  sous-chaîne du pluriel). Les DEUX formes vivent dans le jeu (pluriel :
  raid aztech ; singulier : endgame + bonus Blitz). LEÇON : vérifier la clé
  avec un ancrage de FIN (regex ou grep -oE "…s?"), jamais une sous-chaîne
  nue ; une clé par forme réellement présente dans les données.
- **Attack Program → « Programme d'attaque »** (13/12) : programme de deck
  MOTEUR, non-PO, non-srm = chaîne composée au vol ; clé exacte posée, le
  puits l'attrape au dernier instant (doctrine typologie « programmes
  moteur »). Pas de collision avec « Attack → Attaque » (clé exacte).

- **Famille « Secure Door » (13/12, 3e passe)** : l'inventaire final — forme
  nue + numérotées 1-5 + « Controls » singulier/pluriel = SIX clés, toutes
  posées. La matrice de ta session affichait : HTRB ✓ (« Arrivée de
  l'équipe d'intervention : 12 tours »), caméras ✓ (« Caméra de sécurité
  N »), portes → désormais « Porte sécurisée N ». MORALE DE LA MÉTHODE :
  un nom capturé = inventaire la FAMILLE (regex préfixe + suffixes s? +
  [0-9]) dans TOUS les srm avant la pose — les variantes numérotées ne se
  devinent pas, elles se comptent.

- **« No Wound to Heal » → « Aucune blessure à soigner »** (TABLE-FIX,
  13/12) : la clé d'époque « No wound to heal » existait mais la casse
  du jeu (Title Case) ne matchait pas — Fold() du plugin ne plie que
  l'apostrophe courbe, PAS la casse. Clé exacte posée. CHANTIER PLUGIN
  (candidat) : repli insensible à la casse APRÈS l'échec du match exact
  (jamais avant — les clés casse-alternatives de la doctrine doivent
  garder la priorité du match exact). Gains : toutes les victimes de
  casse d'un coup. Risque : collision arbitraire si deux clés ne
  diffèrent QUE par la casse avec des valeurs différentes.

- **Lab Blast Door → « Porte blindée du laboratoire »** (TABLE-FIX, 13/12) :
  étiquette de porte .srm (×2, non-PO, la forme exacte SANS variante —
  l'inventaire famille n'a trouvé que cette écriture). « blast door » =
  « porte blindée » (corpus : « ouvrirait une porte blindée rien qu'à la
  tchatche », Anarchy ; « derrière cette porte blindée », Free Seattle),
  pas « porte anti-souffle » ni calque.

- **TEMPS NOMINAUX OBSERVÉS (13/12, pour calibration)** : TABLE-FIX simple
  avec inventaire famille + corpus ≈ 3 min (7 appels) ; PO-EDIT simple ≈
  2 min ; DEPLOY complet (crible + compile + pont + journal) ≈ 4 min ;
  l'audit campagne (1241 retraits) ≈ 15 min. Les dépassements = presque
  toujours des commandes mixtes, pas du travail réel.

- **OUTIL_tablefix.sh (13/12)** : diagnostic TABLE-FIX une-commande
  (étape 0 miroir PO + famille + doublons). Cible < 1 min par TABLE-FIX
  simple, tenue dès la première utilisation réelle. Les formes sans
  espace (ex. « SecureDoor1 ») = identifiants internes de props, jamais
  affichés : pas de clés.

- **ESP (13/12)** : « Execute Attacker ESP → Exécuter l'ESP Attaquant »,
  « Creates an Attacker Expert System Program. → Crée un programme de
  système expert d'attaque. » Chaînes moteur de matrice (non-PO, non-srm).
  Convention confirmée par PO + corpus : ESP reste ESP (compétence ESP de
  Blitz, Control ESP, ESP Boost inchangé) ; l'expansion = « système
  expert » (attesté Anarchy). « Renraku Kraftwerk-1 » = nom de deck
  produit (0 attestation corpus, marque Renraku) : PROPRE NON TRADUIT,
  volontairement sans clé.

- **Objets de rue (TABLE-FIX, 13/12)** : Gram/Jazz = drogues de rue, noms
  PROPRES conservés (précédent PO : « Formule médicamenteuse (Jazz) »
  garde Jazz) — seules leurs DESCRIPTIONS se traduisent. Medkit avancé =
  « Trousse de soins avancée » + description posée. CONVENTIONS : Quickness
  = « Rapidité » (le PO lui-même : « {{CC}}Rapidité : » pour le skillcheck),
  Movement = « Déplacement » (corpus 30 Nuits), RNDS = tours, AP = PA.

- **« -24 HP TO CAST » → « -24 PV POUR LANCER »** (TABLE-FIX, 13/12) : la
  ligne de coût des sorts (composée, nombre dynamique). VÉRIFICATION
  ANTI-RÉGRESSION DEMANDÉE PAR HAWK-EYE : la table n'a JAMAIS eu de clé
  TO CAST (0 dans la table, 0 dans les littéraux d'époque — la chasse
  d'alors visait menus/story, pas ces tooltips) : PAS une régression,
  un jamais-traduit. Plage posée : -6 à -48 PV (pas de 6), la mécanique
  des compteurs ; un coût hors plage se capturera à la prochaine
  relecture. PV = convention du jeu (« PV 0 » visible dans le même
  tooltip).
- **Cautionary tale → Avertissement** (13/12/2026) : « conte moral » = contresens (fable à morale ≠ récit d'avertissement). Idiomes : « fait figure d'avertissement », « sert de leçon ». (Signalement HawK-EyE, dialogue Amsel/Doom, PO campagne.)
- **Pattern (comportement) → Manège / cycle** (13/12/2026) : « schéma » = contresens technique. « When does this pattern end? » -> « quand est-ce que ce manège s'arrête ? ». (Signalement HawK-EyE, Dietrich.)
- **Rough waters ahead → Pas de tout repos** (13/12/2026) : « Eaux agitées en vue » = calque littéral qui sonne faux à l oral. Idiome : « la suite n est pas de tout repos ». (Signalement HawK-EyE, Glory.)
- **Get to the point → Venir au fait** (13/12/2026) : « Va aux faits » = calque. Idiome : « Viens au fait, mec. » (Signalement HawK-EyE, Blitz.)
- **Surnoms = noms propres, sans parenthèse** (13/12/2026) : jamais de traduction entre parenthèses après un surnom anglais (« Meat Grinder », pas « Meat Grinder (Hachoir à Viande) »). L absurdité du surnom passe par le contexte. (Signalement HawK-EyE.)
- **Clés de table : jamais U+2019** (14/12/2026) : l apostrophe typographique (E2 80 99) est avalée par le décodage du runtime (0 caractère produit, alors que é passe intact) -> toujours l apostrophe droite dans les clés ; le Fold du plugin fait la jonction avec la courbée de la chaîne de jeu. Les valeurs affichent identique (NGUI aplatit).
- **Écrans de chargement : clé = synopsis intégral** (14/12/2026) : le bodyLabel porte le texte complet multi-paragraphes (376 caractères pour le debrief Bloodline). La clé de table = le texte ENTIEN avec les sauts de paragraphe en \\n littéraux, jamais un extrait. Le parseur les convertit en vrais sauts de ligne.
- **Dead drop → Boîte aux lettres morte** (14/12/2026) : jamais « boîte morte » seul — le terme de métier complet. Et le groupe s écrit TOUJOURS « Schockwellenreiter » (le c de Schock, jamais Shock). (Signalement HawK-EyE, AG Chemie.)
- **Noms d éléments de mission : la donnée doit survivre à la troncature** (14/12/2026) : le journal coupe les noms longs (~38 caractères) — si le nom porte un code ou une quantité, il doit rester court et se terminer par la donnée. « Found on Lab Table » = une paillasse, pas une plaquette. (Signalement HawK-EyE, AG Chemie.)
- **Redoublements anglais : pas de calque** (14/12/2026) : « Thank you. Thank you for everything. » -> un seul « Merci pour tout. » — l emphase émue anglaise par répétition se rend en français par un seul énoncé complet. (Signalement HawK-EyE, épilogue Kristian.)
- **Sniper → tireur d élite** (14/12/2026) : le tireur = « tireur d élite », son arme = « fusil de précision ». Jamais le calque « Sniper » en français (l époque l avait fait à trois endroits, corrigés). Le périmètre : les mentions vivaient toutes dans le PO campagne — mais TOUJOURS recenser les quatre PO avant de conclure. (Signalement HawK-EyE.)
- **Cooldown → Recharge ; Armor Piercing → Perce-armure** (14/12/2026) : les stats de capacités en français de jeu ; recharge = court (convention troncature). Les rôles d équipe suivent les canons des tags d embauche (Spécialiste des armes, Médecin de combat). (Signalements HawK-EyE, écrans d avancement Eiger/Glory.)
- **Shaman → Chaman ; tags d équipe : « Équipier : »** (14/12/2026) : le rôle s écrit chaman, pas Shaman ; les tags d embauche commencent tous par « Équipier : » (jamais Equipage). (Signalement HawK-EyE, Dietrich.)
- **LA TROISIÈME COUCHE : le français gravé dans les .bytes** (14/12/2026) : l époque a cuit certaines traductions dans les données du pack ; le jeu les affiche sans passer par le .mo. Diagnostic : une chaîne affichée qu aucun msgstr ne semble produire = grep le texte dans les .bytes du pack. Correctif : entrée de TABLE avec la chaîne gravée comme clé (français -> français corrigé) ; JAMAIS de chirurgie binaire via le shell émulé (il transcode les octets et corrompt le protobuf). (Signalement HawK-EyE, le Armor Piercing récalcitrant.)
- **LES LIMITES DU SHELL ÉMULÉ — la « ligne géante » n existe pas (CORRECTION du 16/12, investigation de HawK-EyE)** : le message « record limit exceeded (100000) » d awk = la limite de 100 000 ENREGISTREMENTS (LIGNES) traités, PAS des caractères d une ligne ; et le sed émulé plafonne sa SORTIE à ~2,2 Mo — tout sed -i sur un fichier plus gros le TRONQUE SILENCIEUSEMENT (l incident du 15/12 : le PO de 6,1 Mo amputé à 2 293 203 octets, 10 820 msgids, 89 000 lignes avalées). RÈGLE ABSOLUE : sur le PO géant et tout fichier > 2 Mo, UNIQUEMENT l outil d édition chirurgical ou la méthode zone-légère (extraire la zone en fichier léger sous outils/, y travailler, remplacer) ; awk = seulement sur des fichiers < 100 000 lignes. Et l Ingénieur (= the Engineer, la cible de mission) TOUJOURS en majuscule, comme le MKVI.
- **L isolat d extraction** (14/12/2026) : une archive qui contient les docs du projet NE S EXTRAIT JAMAIS à la racine (elle écraserait les versions courantes) : toujours extraire en dossier isolé puis DÉPLACER les seules pièces voulues. Et le cp serveur->PC = UN SEUL cp NU par appel (toute commande complexe bascule l exécution côté PC et perd l accès serveur).
- **Le français HBS se révise à l affichage** (14/12/2026) : le catalogue moteur (Loc/FR/code) reste intact (doctrine 16), mais un libellé HBS jugé mauvais (ex. Conservés) se remplace par une clé table français->français — le puits voit la chaîne affichée. (Signalement HawK-EyE : Conservés -> Équipés sur l écran d équipement.)
- **Le jargon d armes** (16/12, arbitrage HawK-EyE) : magazine -> CHARGEUR (jamais magasin, l erreur de l ère avec un z en plus) ; shoots straight -> « elle tire juste » ; stopping power -> pouvoir d arrêt ✓ (le terme juste de la balistique) ; appreciatively -> satisfait / approbation (le faux-ami reconnaissance). Eiger, l experte, parle en pro.
- **CI Guetteur** (harmonisé 16/12) : programme de surveillance matriciel (Watcher IC). NON attesté dans SR6 VF (le corpus ne connaît pas le Watcher comme programme — ses CI : Patrouilleur 43 attestations, Cerbère 17) ni dans la VF officielle SRR. Choix de l ère (le char_name « CI guetteur ») retenu et capitalisé, pour la cohérence avec CI Cerbère. SIGNALEMENT : harmonisation interne, pas un canon SR6 — à revoir si un futur livre tranche.
- « Bypass / Contourner (le verbe des skillchecks Decking) → HACKER (jamais contourner) » — convention étendue (17/12, la passe complète) : le verbe de l action matricielle dans les libellés {{CC}}Decking{{/CC}} et les objectifs de matrice = hacker/hackez. Les NOMS (contournement de protocole, code de contournement) et les usages PHYSIQUES/FIGURÉS (contourner une zone, un problème) restent contourner/contournement. Source : l extension naturelle des règles figées « Override the door lock → Hacker la porte » et « Bypass the protocols → Hacker les protocoles » (§ règles figées) ; la passe du 17/12 en a corrigé 16 occurrences dans le PO (mot de passe, verrouillage, la porte du coffre, le code d autorisation ×5, le pare-feu ×4, les pièces, le verrou ×2).

- **Hacker (le nom de personne) : le hacker ; au féminin LA HACKEUSE** (arbitrage 18/12/2026, HawK-EyE) :
  « hacker » est masculin en usage — jamais « cette hacker » ni « une hacker ». Pour une
  femme (la réplique de Karl sur Janet : *Because you like that hacker, Janet.*) →
  « Parce que tu aimes **cette hackeuse**, Janet. » Le verbe « hacker » (la porte, les
  protocoles) reste inchangé, voir les conventions Override.

- **Ace (le surnom que Monika donne au joueur) → « l'artiste »** (arbitrage d'époque,
  CONFIRMÉ par HawK-EyE 19/12/2026, INTANGIBLE) : le vocatif récurrent de Monika
  (« Good job, ace! », « Hello, ace », « Stop calling me "ace" ») se rend TOUJOURS
  par « l'artiste » — jamais « l'as ». L'idiome « ace in the hole » = un cas
  SÉPARÉ : « l'atout dans la manche ». NE PAS rebrander : la tentative du 19/12
  (47 remplacements vers « l'as ») a été intégralement révertée sur l'ordre de
  HawK-EyE. LA LEÇON : un arbitrage d'époque non consigné au glossaire = un arbitre
  à la merci de la première passe zélée.

- **Good God (l'exclamation) → « Mon Dieu »** (arbitrage 19/12/2026, la passe
  globale) : l'époque écrivait « Bon dieu » (le d minuscule faute + la forme
  bovine). Le rendu canonique de l'exclamation anglaise = « Mon Dieu. »
  (13 occurrences corrigées le 19/12). Le registre laisse « Bon sang » pour
  les variantes plus douces (« Good grief »).

- **ley line → « ligne de ley »** (canon 19/12/2026, l'arbitrage de HawK-EyE) :
  le terme ésotérique français standard + le SR6 VF. Trois rendus
  coexistaient (le PO « ligne de ley » ✓, la table « Ligne ley », le
  moteur HBS « Ligne de force ») : harmonisés en « ligne de ley »
  partout, la table surchargeant même le français embarqué du moteur.
  Les bonus : « Lignes de ley visibles (à travers le brouillard) ».

- **Hans Brackhaus / Lofwyr → LE VOUS** (canon 19/12/2026, l'arbitrage de
  HawK-EyE) : face au Grand Dragon du final, le héros vouvoie de bout en
  bout. Le convo 52c5d802 audité intégralement : un seul tu résiduel
  viré (« Je vais vous croire sur parole, alors. »). Le personnage
  vouvoie déjà le héros, la symétrie est la règle.

- **Shotgun → fusil à pompe** (20/12/2026) : ARBITRAGE FINAL HawK-EyE — « fusil à pompe » partout (labels, focus « Fusil à pompe I/II/III », descriptions, dialogues ; 37 occurrences harmonisées, l'ancienne variante « fusil de chasse » éradiquée : 0 restante). Arbitre aussi la revue type 15 (le canot HBS disait « Fusil de chasse »).
- **Street (étiquette) → Gamin des Rues** (20/12/2026) : arbitré face au canot HBS « Rue » lors de la revue type 15 — on garde notre formulation.

- **Revue type 15 T4 — le jargon d'interface** (arbitré 20/12/2026, revue à deux HawK-EyE) :
  AOE → **AE** (abandon ZAE) ; RNG → **PORTÉE** ; Cooldown → **Recharge** (court,
  lisible en combat) ; L./R. Arm, L./R. Leg → **Bras g./Bras d./Jambe g./Jambe d.** ;
  Unarmed → **Mains nues** ; Throwing Weapons → **Armes de lancer** ; ESP/PEE →
  **ESP** (l'usage standard FR, PEE abandonné) ; Persona → **Persona** (majuscule) ;
  (Auto Save) → **(Sauvegarde auto)** ; Autosaved → **Sauvegardé automatiquement** ;
  HI RES SCALE MODE → **MODE HAUTE RÉSOLUTION** ; CUSTOM → **PERSO** ; Exit →
  **Quitter** (cohérent avec « Quitter le jeu ») ; Gender → **Genre** (traduction
  2026, assumer le terme moderne) ; CONTENT → **CONTENU** ; Class (drones) →
  **Classe** ; REWARD CODE UNLOCK → **DÉBLOCAGE PAR CODE DE RÉCOMPENSE** (« premium »
  était une invention) ; Tags → **Tags** (contexte UGC) ; Out of Ammo → **À court
  de munitions** ; MISSION FAILED → **ÉCHEC DE LA MISSION !** ; Total Profit →
  **Bénéfice total :** ; Equipment in Stash → **Équipement en réserve** (harmonisé
  avec IN STASH → EN RÉSERVE) ; Wide Load → **Dispersion élargie** (les deux
  traductions précédentes étaient fausses) ; Spray and Pray → **Arroser et prier**
  (gardé, la couleur de l'ère).
  Garde du canon confirmée : Corps, Compétences, Vigilance, ligne de ley
  (VÉRIFIÉ : la Magie des Ombres p.114 — « lignes ley » = le nom européen,
  exact pour Berlin), Armes de mêlée, Soigné/Réanimé/Vidé, Incantation, persona
  matriciel, Ligne de ley partout.
- **MUSIC VOLUME → « VOLUME MUSIQUE »** (20/12/2026, HawK-EyE) : l'ancien
  « VOLUME DE LA MUSIQUE » était tronqué à l'écran (« VOLUME DE LA MUSIQU.. »).
  Forme courte, tout le monde comprend — et l'écran n'élague plus.

- **Astral Perception → « Perception astrale »** (harmonisé 20/12/2026, arbitrage
  suite à signalement en jeu) : terme OFFICIEL confirmé au Grimoire des Ombres /
  errata La Magie des Ombres (p. 24) et glossaire SR-JDR. Convention : majuscule au
  nom du pouvoir (« Perception »), minuscule à l'adjectif (« astrale ») — JAMAIS
  « Astrale » ni « Astral » seul, et jamais laissée en anglais. Formule harmonisée
  des jets de compétences : « Utilisez votre Perception astrale pour... ».

## Pseudonymes (convention)
- **The Smiling Bandit** → « Le bandit souriant », signature complète : « - Le bandit souriant <Frappe à nouveau !/Ha-Ha-Ha> » (insécable avant !). Vocatifs dans les fils : « Bandit ». Règle : traduire un pseudonyme seulement si une forme FR existe déjà dans le corpus, sinon le conserver.

## Versionnage (convention du projet, 20/12/2026)
- Pré-release : **0.xxx** (aucune release publiée à ce jour).
- Première release publique : **1.0**, puis 1.1.xxx.
- Chainage interne : v161-v169 (Drive/E:) = 0.161-0.169 ; v159/v160 (GitHub) gardent leur étiquette.

## Règles P2 (0.170)
- **smartlink** : minuscule en texte courant (canon SR6 VF p.50) ; suffixe « (Smartlink) » des noms d'objets conservé.
- **Policlub Humanis** : l'organisation en majuscules ; « policlub » générique en minuscule.
- **Schéma Panel** : Console de contrôle (contrôle), Boîtier de commande (portes), Lecteur (badges/cartes), Panneau (électrique/ascenseur), Tableau (électrique).

## Ghost Rats (canon SOX VF)
- **Ghost Rat / Geisterratten** → **Geistratte** (une Geistratte, le collectif : les Geistratten). Convention du lore officiel : les francophones gardent le nom allemand (cf. « SOX — Ombres radioactives d'Europe », Black Book ; Shadowhelix).

- « Flux State (le) — CANON SR6 VF : le terme reste EN ANGLAIS, majuscules
  à Flux et State, comme decker/IC/commlink. Source : 30 Nuits p. 2 :
  "l'ancien Flux State de Berlin". Aucune occurrence d'"État-flux" dans
  le corpus (vérifié 21/12/2026). Les épilogues "État-flux" basculent vers
  "Flux State" à la prochaine passe. » (arbitrage corpus, 21/12/2026)
