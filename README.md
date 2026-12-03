# Shadowrun: Dragonfall — Traduction française

Traduction française complète et revue en profondeur de *Shadowrun: Dragonfall – Director's Cut* : **18 566 entrées de campagne, 100 % traduites**, auxquelles s'ajoute la traduction du **pack de contenu `berlin` (1 073 entrées)** : les objets, sorts, capacités et libellés d'interface du pack Berlin (fétiches, barrières d'air, drones, implants, etc.) s'affichent désormais eux aussi en français.

Le dépôt contient quatre fichiers de traduction :

| Fichier | Contenu | Utilisation |
|---|---|---|
| `DragonfallExtended.po` / `DragonfallExtended.mo` | Campagne Dragonfall Director's Cut (18 566 entrées) | Le `.mo` est le fichier utilisé par le jeu |
| `berlin.po` / `berlin.mo` | Pack de contenu `berlin` (1 073 entrées : objets, sorts, capacités) | Le `.mo` est le fichier utilisé par le jeu |

> Les `.mo` sont déjà compilés et prêts à l'emploi ; les `.po` sont les sources (à ouvrir dans Poedit si vous voulez relire ou modifier la traduction).

## Mise à jour majeure (30/11/2026) : une nouvelle base de travail

Cette version remplace intégralement l'ancienne traduction du fichier `DragonfallExtended.po`. Pour rappel, la version précédente reposait pour une large part sur des traductions automatiques (Google Translate, 2020), qui restaient perfectibles : phrases calquées sur l'anglais, fautes d'accord, formulations gauches, incohérences de registre entre les personnages.

### La démarche

**1. Relecture et correction intégrale des 18 566 entrées du fichier**, entrée par entrée, avec la traduction originale anglaise sous les yeux à chaque fois. Objectif : éliminer les calques de l'anglais, les lourdeurs et les fautes, tout en respectant le ton et le rythme de l'écriture de Dragonfall.

**2. Traduction assistée par IA (Mistral, via Vibe)**, utilisée comme un outil au service d'un travail humain : proposition de reformulations, harmonisation du style, détection des coquilles. Chaque proposition a été validée ou corrigée manuellement.

**3. Un vrai travail d'harmonisation :**
- Registres de langue respectés : vouvoiement du joueur envers les PNJ, tutoiement entre coéquipiers, argot des rues de Berlin là où il se doit
- Personnages fidèles : Eiger reste sèche, Blitz reste un decker bavasseur, Dietrich garde son cœur de barde

**4. Corrections ciblées** : réparation de 79 entrées dupliquées, reformulation de plus d'une centaine de passages jugés trop raides, correction des fautes d'accord et de frappe restantes.

**5. Test en jeu continu** : chaque version a été jouée et vérifiée à l'écran, et les retours de test ont alimenté les corrections de la version suivante, jusqu'à cette publication.

### Mise à jour du 03/12/2026 : pack Berlin, glossaire et correctifs v63

- **Nouveau : traduction du pack de contenu `berlin`** (1 073 entrées). Ce pack définit les objets et capacités utilisés par la campagne (sorts, fétiches d'invocation, drones, implants, armes) : sans lui, ces noms et descriptions restaient affichés en anglais pendant le jeu. Les deux fichiers s'installent chacun dans leur dossier `loc\fr` (voir ci-dessous).
- **Correctifs de la campagne (v63)** : harmonisation des chiffres et statuts avec les textes anglais sources (Saignement, Bleeding, On Fire, griffes), libellés d'armes et d'équipement (Enfield, Renraku, katana forgée main), fétiches d'invocation Feu et Terre alignés sur le patron des autres fétiches, et corrections de formulations relevées lors des tests en jeu.
- **Publication du glossaire** : le fichier [`GLOSSAIRE.md`](GLOSSAIRE.md) documente les choix de traduction terme par terme (terminologie officielle, argot conservé en VO, noms propres allemands, etc.).

## Un glossaire construit sur des sources solides

Traduire Shadowrun, ce n'est pas seulement traduire des phrases : c'est parler une langue, celle des rues de 2075. Pour que chaque terme soit le bon, le vocabulaire a été arbitré terme par terme, à partir de **quatre sources croisées** :

**1. Les livres de règles officiels français** (Shadowrun 5e et 6e édition) : la terminologie officielle de l'éditeur a primé pour tout ce qui touche aux mécaniques et à la magie. Ainsi, les mages lancent des *sortilèges* par *Sorcellerie* et *invoquent* des esprits par *Conjuration*, conformément aux aides de jeu SR6 officielles.

**2. La traduction officielle de Shadowrun Returns** (le jeu de base) : décompilée et comparée entrée par entrée, pour que Dragonfall parle exactement la même langue que le jeu dont il est l'extension. Capacités, attributs, dégâts, libellés de combat : tout a été aligné.

**3. Le glossaire légué par l'ancienne équipe de traduction (2015)** : repris, trié, et corrigé là où il divergeait des sources officielles.

**4. Un méta-glossaire d'arbitrage construit pendant le travail** : des centaines de termes, leurs occurrences dans le jeu, leurs traductions concurrentes, et pour chacun une décision canonique figée et appliquée partout (voir [`GLOSSAIRE.md`](GLOSSAIRE.md)). Quelques exemples des règles retenues :

- **APEX** reste sans article, majuscules comprises : c'est un nom, pas un nom commun
- **IC** (Intrusion Countermeasure) reste en VO, comme dans les livres de règles
- L'argot des ombres reste en VO là où il fait partie de la langue : *chummer*, *drek*, *geek*, *soykaf*
- Les termes d'implants restent techniques : *deck*, *decker*, *credstick*, *rigger*
- L'allemand de Berlin est respecté : *Kreuzbasar*, *Feuerstelle*, *kiez*
- Les noms allemands et les désignations comme *Knight Errant* ne sont pas traduits

## Comment jouer en français

### Installation de la traduction

Les fichiers `.mo` compilés sont fournis sur ce dépôt : pas besoin de les recompiler.

1. Téléchargez `DragonfallExtended.mo` et `berlin.mo` (ce dépôt)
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

Une fois dans le jeu, vous devriez voir les menus en français. Mais attention ! Lorsque vous créez une nouvelle campagne, après la création du personnage, l'écran de chargement et les dialogues sont en anglais. Bizarrement, le jeu ne prend pas en compte les fichiers de traduction lorsqu'on démarre une nouvelle campagne. Pas de panique : revenez au menu principal (ou redémarrez le jeu), puis chargez la partie sauvegardée automatiquement et le jeu passera en français.

## Remerciements et suite

Ce travail est le fruit d'une collaboration entre un passionné de longue date et les outils d'IA de Mistral. Le fichier continue d'être amélioré : les retours des joueurs (typos, maladresses, incohérences) sont les bienvenus via les *Issues* du dépôt.

Bonne course dans les ombres de Berlin.
