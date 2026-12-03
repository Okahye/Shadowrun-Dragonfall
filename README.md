# Shadowrun: Dragonfall — Traduction française

## Description de la traduction

Traduction française complète et revue en profondeur de *Shadowrun: Dragonfall – Director's Cut* : 
**18 566 entrées de campagne, 100 % traduites**, plus le **pack de contenu `berlin` (1 073 entrées : objets, sorts, capacités, libellés d'interface)**.

Le dépôt contient :

| Fichier | Contenu | Utilisation |
|---|---|---|
| `DragonfallExtended.po` / `DragonfallExtended.mo` | Campagne Dragonfall Director's Cut (18 566 entrées) | Le `.mo` est le fichier utilisé par le jeu |
| `berlin.po` / `berlin.mo` | Pack de contenu `berlin` (1 073 entrées) | Le `.mo` est le fichier utilisé par le jeu |
| `GLOSSAIRE.md` | Choix de traduction terme par terme | Documentation |

> Les `.mo` sont déjà compilés et prêts à l'emploi ; les `.po` sont les sources (à ouvrir dans Poedit si vous voulez relire ou modifier la traduction).

## Installation

### Installer les fichiers de traduction

Les fichiers `.mo` compilés sont fournis sur ce dépôt : pas besoin de les recompiler.

1. Téléchargez `DragonfallExtended.mo` et `berlin.mo`
2. Allez dans `\Shadowrun Dragonfall Director's Cut\Dragonfall_Data\StreamingAssets\ContentPacks\`
3. Créez, dans chacun des deux dossiers de packs ci-dessous, l'arborescence `data\loc\fr` si elle n'existe pas encore :
   - `DragonfallExtended\data\loc\fr\`
   - `berlin\data\loc\fr\`
4. Copiez :
   - `DragonfallExtended.mo` dans `ContentPacks\DragonfallExtended\data\loc\fr\`
   - `berlin.mo` dans `ContentPacks\berlin\data\loc\fr\`

> Chemins complets :
> `\Shadowrun Dragonfall Director's Cut\Dragonfall_Data\StreamingAssets\ContentPacks\DragonfallExtended\data\loc\fr\DragonfallExtended.mo`
> `\Shadowrun Dragonfall Director's Cut\Dragonfall_Data\StreamingAssets\ContentPacks\berlin\data\loc\fr\berlin.mo`

Si vous préférez compiler vous-même les `.mo` à partir des sources `.po` (par exemple avec **Poedit** ou la commande `msgfmt DragonfallExtended.po -o DragonfallExtended.mo`), le résultat doit remplacer le `.mo` correspondant au même endroit.

### Passer le jeu en français

1. Installez le jeu et lancez-le une première fois (permet d'initialiser les clés dans l'éditeur de registre)
2. Ouvrez `Regedit.exe`
3. Allez dans `HKEY_CURRENT_USER\Software\Harebrained Schemes\Dragonfall`
4. Double-cliquez sur `Settings.Language_h2828946908`
5. Changez la valeur `"NONE"` en `"FR"`
6. Fermez regedit et lancez le jeu

Une fois dans le jeu, vous devriez voir les menus en français. Attention : après la création d'un personnage dans une nouvelle campagne, l'écran de chargement et les dialogues restent en anglais (le jeu ne charge pas la traduction au lancement d'une nouvelle campagne). Revenez au menu principal, puis chargez la partie sauvegardée automatiquement : le jeu passera en français.

## Changelog

### 03/12/2026 — v63 : pack Berlin, glossaire et correctifs

- **Traduction du pack de contenu `berlin`** (1 073 entrées) : objets et capacités utilisés par la campagne (sorts, fétiches d'invocation, drones, implants, armes), qui restaient auparavant affichés en anglais. S'installe dans son propre dossier `loc\fr` (voir Installation).
- **Correctifs de la campagne (v63)** : harmonisation des chiffres et statuts avec les textes anglais sources (Saignement, Bleeding, On Fire, griffes), libellés d'armes et d'équipement (Enfield, Renraku, katana forgée main), fétiches d'invocation Feu et Terre alignés sur le patron des autres fétiches, et corrections de formulations relevées lors des tests en jeu.
- **Publication du [`GLOSSAIRE.md`](GLOSSAIRE.md)** : les choix de traduction terme par terme, documentés et figés.

### 30/11/2026 — refonte complète de la traduction

Cette version remplace intégralement l'ancienne traduction de `DragonfallExtended.po`, qui reposait pour une large part sur des traductions automatiques (Google Translate, 2020) : phrases calquées sur l'anglais, fautes d'accord, formulations gauches, incohérences de registre entre les personnages.

**Relecture et correction intégrale des 18 566 entrées**, entrée par entrée, avec l'anglais sous les yeux à chaque fois, assistée par IA (Mistral) comme outil de proposition et de relecture : chaque proposition a été validée ou corrigée manuellement. Test en jeu continu, chaque version jouée et vérifiée à l'écran.

**Harmonisation :**
- Registres de langue respectés : vouvoiement du joueur envers les PNJ, tutoiement entre coéquipiers, argot des rues de Berlin là où il se doit
- Personnages fidèles : Eiger reste sèche, Blitz reste un decker bavasseur, Dietrich garde son cœur de barde
- Réparation de 79 entrées dupliquées, reformulation de plus d'une centaine de passages jugés trop raides, correction des fautes restantes

**Un glossaire construit sur des sources solides**, le vocabulaire arbitré terme par terme à partir de quatre sources croisées :
1. Les livres de règles officiels français (SR5/SR6) : terminologie officielle pour les mécaniques et la magie (*sortilèges* par *Sorcellerie*, esprits *invoqués* par *Conjuration*)
2. La traduction officielle de Shadowrun Returns, décompilée et comparée entrée par entrée
3. Le glossaire légué par l'ancienne équipe de traduction (2015), repris et corrigé
4. Un méta-glossaire d'arbitrage construit pendant le travail : pour chaque terme, ses occurrences, ses traductions concurrentes et une décision canonique appliquée partout (voir [`GLOSSAIRE.md`](GLOSSAIRE.md))

Quelques règles retenues : **APEX** reste sans article ; **IC** reste en VO comme dans les livres de règles ; l'argot des ombres reste en VO (*chummer*, *drek*, *geek*, *soykaf*) ; les termes techniques restent en VO (*deck*, *decker*, *credstick*, *rigger*) ; l'allemand de Berlin est respecté (*Kreuzbasar*, *Feuerstelle*, *kiez*) ; les noms propres allemands et les désignations comme *Knight Errant* ne sont pas traduits.

## Remerciements et suite

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Le fichier continue d'être amélioré : les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonne course dans les ombres de Berlin.
