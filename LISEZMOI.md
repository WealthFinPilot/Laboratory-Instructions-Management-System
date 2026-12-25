# Laboratory Instructions Management System

**Dire à l'atelier où couper, avant qu'il ne soit trop tard.** Un moteur de règles qui transforme la demande d'un
client en instructions de prélèvement et d'usinage, chacune justifiée par l'article de norme qui l'impose.

> Projet personnel de Sébastien Oger, gestionnaire de système de management de la qualité, né de son expérience en
> laboratoire d'essais accrédité. Ce dépôt raconte le projet : le problème, la démarche, la structure et
> l'application. Le code et le classeur des règles restent privés.
>
> Les schémas existent en version interactive : chaque lien **▶** ouvre la page dans votre navigateur.
>
> *English version: [README.md](README.md).*

Dans un laboratoire, un LIMS est d'ordinaire un *Laboratory Information Management System* : le logiciel qui
enregistre les échantillons et leurs résultats. Celui-ci gère autre chose : les **instructions**, c'est-à-dire ce
qu'il faut faire d'un échantillon *avant* de le détruire.

## Un morceau d'acier arrive au laboratoire

Une entreprise fabrique des plaques d'acier pour un pont, ou des poutres pour un bâtiment. Avant de livrer, elle doit
prouver que son acier tient ce qu'il promet. Pour le savoir, on en casse un morceau : c'est le métier d'un
laboratoire d'**essais destructifs**.

| ![Des coupons de formes variées : cornière, barre, tube, plaque](images/illustrations/1-coupon.png) | ![Une éprouvette ronde, en forme d'haltère](images/illustrations/2-specimen.png) | ![L'éprouvette placée dans l'épaisseur du coupon, au quart de l'épaisseur](images/illustrations/3-sampling.png) |
|:---:|:---:|:---:|
| **1. Le coupon** | **2. L'éprouvette** | **3. Le prélèvement** |

1. **Le coupon** : l'échantillon que le client envoie, découpé dans son produit.
2. **L'éprouvette** : la pièce usinée dans le coupon, puis tirée jusqu'à la rupture (l'**essai de traction**)
   ou frappée par un pendule (l'**essai d'impact**). Sa forme et ses cotes sont fixées par une norme.
3. **Le prélèvement** : l'endroit du coupon où l'éprouvette est taillée. Ce n'est pas un choix de l'opérateur : les
   normes le dictent.

## Pourquoi l'endroit compte

Un même coupon ne donne pas le même résultat selon l'endroit où l'on prend l'éprouvette. Deux exemples parmi des
dizaines :
- **la fabrication laisse un sens** : une plaque passée entre des rouleaux (le laminage) ne résiste pas de la même
  façon en long et en travers ;
- **la découpe laisse une trace** : certaines techniques de coupe, comme la torche, chauffent et altèrent le métal près
  du bord.

Les normes en tiennent compte : elles disent dans quel sens prendre l'éprouvette, et quelle bande retirer avant de
l'usiner.

| ![Le laminage : la plaque passe sous un rouleau](images/illustrations/4-rolling.png) | ![Sens long : dans le sens du laminage](images/illustrations/5-longitudinal.png) | ![Sens travers : en travers du laminage](images/illustrations/6-transverse.png) |
|:---:|:---:|:---:|
| **Le laminage** | **Sens long** | **Sens travers** |

| ![Un chalumeau](images/illustrations/7-torch.png) | ![La bande chauffée par la coupe, à retirer avant l'usinage](images/illustrations/8-torch-cut-edge.png) |
|:---:|:---:|
| **La coupe à la torche** | **La bande chauffée, à retirer** |

Tout cela est écrit dans les normes. Encore faut-il savoir lesquelles s'appliquent, dans quelle édition, et dans quel
ordre les lire.

## Couper, c'est sans retour

Un essai destructif détruit, par définition : c'est normal, c'est le métier. Mais une éprouvette usinée au mauvais
endroit, dans le mauvais sens ou à la mauvaise taille ne se rattrape pas. La matière est partie. Il reste à annoncer
au client qu'il faut un nouveau coupon, s'il en existe encore un, et que sa livraison attendra.

Or chaque coupon déclenche une cascade de petites décisions. Quel produit, quelle norme de produit, quelle norme
d'essai, quelle édition ? Quelle forme d'éprouvette, de quelle taille, selon l'épaisseur ? À quelle profondeur, à
quelle distance des bords, dans quel sens ? Faut-il retirer un bord coupé à la torche ? La machine du laboratoire
peut-elle tenir cette éprouvette ? Le client a-t-il imposé autre chose, et en a-t-il le droit ? Mises bout à bout,
ces décisions dessinent des milliers de scénarios : le moteur en recense 17 120. Et des coupons, il en arrive des
dizaines par jour.

Il y a de quoi se tromper, même pour un expert. Et un laboratoire **accrédité**, audité sur sa capacité à appliquer
les normes à la lettre, n'a pas droit à l'erreur : son rapport engage sa signature, et le client s'en sert pour livrer.

La bonne nouvelle : ce travail colossal est **déterministe**. Pour un même coupon et une même demande, les normes
donnent toujours la même réponse, à condition de les lire toutes, dans le bon ordre, sans oublier une ligne. Une
machine le fait mieux qu'une personne pressée, pourvu que quelqu'un ait eu la rigueur et la patience de lui écrire
les règles. C'est ce que j'ai fait.

## Où le projet intervient

Dans un laboratoire, une demande traverse plusieurs étapes : la réception, la traduction de la demande en consignes
techniques, la préparation des éprouvettes, l'essai, le rapport. Le projet en isole un maillon, la **traduction
métier** : passer de « voici mon coupon et ce que je veux » à « voici quoi couper, où, et pourquoi ».

![La chaîne d'opérations du laboratoire, de la demande au rapport](images/schemas/1-chaine-operations.gif)

**▶ [Ouvrir le schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/1-chaine-operations.html)** : survolez ou sélectionnez une étape
pour voir ce qu'elle reçoit et ce qu'elle produit.

La rangée du milieu est le maillon que le projet automatise ; la ligne pointillée, le trajet physique du coupon. Le
coupon et l'information ne voyagent pas ensemble : le coupon peut arriver à n'importe quelle étape jusqu'à la
traduction métier, l'information arrive au compte-gouttes.

## L'outil en usage



L'application tourne dans le navigateur, sur la tablette du poste de réception, en français ou en anglais. Les
captures suivent un mandat fictif, c'est-à-dire une commande de client : trois coupons (une plaque, un tube, une
poutre en H) et quatre essais de traction. Elles datent d'avant l'essai d'impact, que le moteur couvre désormais.

![Réception : la forme de chaque coupon et le colis reconstitué](images/captures/1-receiving.jpeg)

**1. Réception.** L'opérateur décrit ce qu'il a sous les yeux, dans l'ordre où il l'observe : le colis, puis chaque
coupon (sa forme, ses cotes, son matériau), puis les essais demandés. Si la demande du client est complète, l'écran la
**contrôle** ; sinon, il la **complète** : le coupon répond à ce que le client n'a pas dit, et on ne demande au client
que ce que le coupon ne peut pas dire.

| ![Coupons : coulée, matériau, cotes et paramètres de chaque coupon](images/captures/2-coupons.jpeg) | ![Essais : pour chaque coupon, la méthode, le nombre d'éprouvettes et leur sens](images/captures/3-tests.jpeg) |
|:---:|:---:|
| **2. Coupons** | **3. Essais** |

**2 et 3. Coupons et essais.** Pour chaque coupon : sa coulée (le lot de fabrication de l'acier), son matériau, ses
cotes ; puis, pour chaque essai, la norme d'essai, le nombre d'éprouvettes et leur sens.

![Instruction : vue 3D du prélèvement, contrôle de l'éprouvette, plan d'extraction et d'usinage, sources](images/captures/4-instructions.jpeg)

**4. Instruction.** Pour chaque couple coupon × essai, le moteur rend sa réponse : une vue 3D de l'éprouvette dans le
coupon, son esquisse cotée, les consignes de découpe et d'usinage, et l'article de norme derrière chacune. Le tout
part à l'atelier dans un rapport PDF.

![Canva : une éprouvette affinée à la main, sans relancer le mandat](images/captures/5-canva.jpeg)

**Canva.** Un écran pour affiner un seul essai à la main, sans relancer tout le mandat : le même moteur tranche, et
une correction faite sur un coupon se reporte à tous ses essais, après confirmation.

![L'application : de la tablette de réception au rapport pour l'atelier](images/schemas/3-reception.gif)

**▶ [Ouvrir le schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/3-reception.html)** : les quatre étapes de la saisie, ce que le
serveur calcule à chacune, et ce qui est enregistré.

## Comment il décide

> La norme ouvre un espace de solutions. Les limites du laboratoire le réduisent. Sa préférence y choisit un point.
> Le client peut imposer un autre point, s'il reste dans l'espace.

| Réalité | Traitement dans le moteur |
|---|---|
| Obligation de la norme | Règle, nœud de l'arbre de décision |
| Limite du laboratoire (capacité d'une machine) | Convention et seuil déclarés |
| Préférence du laboratoire (cadence, matière du client) | Convention qui referme un choix que la norme laisse ouvert |
| Demande du client | Prime si elle reste dans l'espace, sinon arbitrage expert |
| Recommandation de la norme | Affichée, jamais imposée |
| Flou de la norme | Décision écrite une fois pour toutes, ou arbitrage au cas par cas |

Pour chaque coupon et chaque essai, le moteur rend l'une de quatre issues, jamais une réponse approximative :
- **instruction complète** : quoi couper, où, comment, et pourquoi ;
- **information manquante** : laquelle, et qui doit la fournir (le client, ou une mesure du laboratoire) ;
- **hors branche** : le cas sort de ce que les règles couvrent (une autre norme, un autre produit) ;
- **arbitrage expert** : la norme laisse un choix que seule une personne qualifiée peut trancher ; le moteur dit
  pourquoi.

Trois règles de discipline :
- **Inconnu ne veut pas dire non** : une condition sans donnée mène à « information manquante », jamais à un refus.
- **Une donnée qui ne peut pas empêcher l'instruction n'est pas une question** : elle reçoit une valeur par défaut, et
  l'opérateur n'a pas à la saisir.
- **80 %, pas 100 %** : on couvre les cas qui arrivent ; le reste sort en arbitrage expert, avec sa raison.

Chaque point de la constellation ci-dessous est un chemin de décision complet : de la forme du produit et de sa norme
jusqu'à l'éprouvette retenue, ou jusqu'à l'issue qui l'arrête. L'animation suit une demande, question après question.

![Constellation des chemins de décision : une demande suivie question après question](images/schemas/2-constellation.gif)

**▶ [Ouvrir la constellation interactive](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/2-constellation.html)** : filtrez par essai, tournez la
sphère, sélectionnez un point pour lire son chemin.

## Comment je sais qu'il a raison

Un moteur de décision qui se trompe est pire que pas de moteur : il se trompe avec assurance. La preuve fait donc
partie de la construction.

![Du référentiel au dossier, et la preuve qui court en parallèle](images/schemas/4-pipeline-preuve.gif)

**▶ [Ouvrir le schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/4-pipeline-preuve.html)** : chaque étape, ce qu'elle lit, ce
qu'elle produit, et où la preuve la recoupe.

- **Un référentiel relationnel, seul lieu d'édition.** Les règles vivent dans un classeur de **27 tables**,
  chacune avec sa clé ; chaque ligne porte le verdict de l'expert. Leurs noms disent leur rôle :

  | Domaine | Tables |
  |---|---|
  | Les normes, leurs éditions, les produits qu'elles couvrent, leurs passages et leurs renvois | `Documents`, `Formes`, `DocumentFormes`, `Specifications`, `Elements`, `Renvois`, `NombresVerifies`, `Sources` |
  | Les familles de règles, les questions qu'elles posent, leurs réponses admises et leurs seuils | `Essais`, `Branches`, `BrancheFormes`, `BrancheDocuments`, `Variables`, `BrancheVariables`, `Valeurs`, `Seuils`, `Recommandations` |
  | L'arbre de décision, ses conditions, les éprouvettes, leurs cotes, leurs justifications et leurs illustrations | `Decisions`, `Transitions`, `Conditions`, `Configurations`, `CotesEprouvettes`, `Justifications`, `BlocsInstructions`, `Inclusions`, `Illustrations` |
  | La grille de cas, chacun avec son issue attendue | `Cas` |

- **Une compilation.** Chaque arbre est mis à plat en une table de décision : une ligne par chemin, avec ses
  conditions et son issue.
- **Un filtre SQL déterministe.** À partir d'une demande écrite « variable = valeur », une requête de base de données
  tire de la table de décision le dossier d'un essai : issue, éprouvette, consignes, sources. Aucune part de hasard :
  même demande, même réponse.
- **Une preuve d'équivalence.** Sur chaque cas de la grille, le filtre rend la même issue, le même chemin, les mêmes
  consignes et les mêmes sources qu'un parcours direct de l'arbre, calculé par un autre chemin ; et aucune règle n'en
  chevauche une autre.
- **Un contrôle lui-même mis à l'épreuve.** Des erreurs sont plantées exprès (une règle en double, une issue changée) et
  la preuve doit les signaler : un contrôle qui laisse passer une erreur connue ne prouve rien.

## En chiffres

- **16 familles de règles**, 11 pour l'essai de traction et 5 pour l'essai d'impact :
  - traction : plaques, profilés et barres couverts par ASTM A6/A6M-24a ; ASTM A370-24 seule, et ses tubes ; ASTM
    E8/E8M-25 (métaux autres que l'acier et l'inox), et ses tubes ; CSA G40.20/G40.21-13 pour les plaques, les
    profilés, les barres et les profilés creux ;
  - impact (Charpy, entaille en V) : ASTM A370-24 avec E23-25, et ses tubes ; CSA G40.20/G40.21-13, et ses profilés
    creux ronds ; produits ASTM A6 par ASTM A673/A673M-17.
- **45 variables d'entrée**, chacune qualifiée par famille : obligatoire, facultative avec une valeur par
  défaut, ou déduite par les règles ; et par source : le client, la mesure ou le constat du laboratoire à la réception.
- **17 120 règles compilées** depuis les arbres : autant de chemins de décision.
- **1 812 cas de test**, validés par l'expert avant toute exécution : 1 179 instructions complètes,
  188 informations manquantes, 352 hors branche, 93 arbitrages expert. Cette grille
  est construite pour couvrir les chemins ; elle ne mesure pas la répartition réelle des demandes.
- **185 passages de normes référencés** (désignation, édition, article), et les conventions du laboratoire
  qui en referment les choix.
- **57 tests automatisés** du serveur et de la traduction de l'écran ; les règles, elles, se prouvent sur la grille.

## Exemple de sortie

[Le rapport d'instruction du mandat fictif (PDF)](exemples/Report-temoin-En.pdf), produit par l'application : ce que
reçoit l'atelier, pour le mandat des captures. En tête, l'état du mandat ; puis, coupon par coupon, l'éprouvette à
préparer, ses consignes, ses cotes et ses sources. Il est en anglais, comme les captures (l'application l'écrit aussi
en français), et cite les normes sans en reproduire les figures.

## L'IA pour construire, jamais pour décider

Construit avec Claude Code, un agent de programmation. L'IA cherche, lit, extrait et propose : passages de normes,
règles, code. L'expert juge chaque passage, chaque règle et chaque cas (oui, non, correction). À l'exécution, aucun
modèle de langage : un filtre SQL déterministe, dont on peut prouver le comportement. La méthode en détail :
[construire avec une IA](docs/methode.md).

## Ce que ce dépôt ne contient pas

- **Le code.** Le moteur, le filtre, les contrôles et l'application restent privés. Ce dépôt en montre la structure,
  la démarche et le résultat.
- **Le classeur des règles.** Les noms de ses tables et les chemins de décision de la constellation sont montrés ; le
  classeur lui-même, ses passages, ses justifications et ses cas de test restent privés.
- **Le texte des normes.** Les normes ASTM et CSA sont sous licence : le projet cite la désignation, l'édition et
  l'article de chaque passage ; il ne reproduit ni texte ni figure lisible.
- **Aucune donnée client.** Le mandat et les cas sont fictifs ou construits pour couvrir les chemins.

## Limites

- Traction et impact seulement ; les autres essais (dureté, pliage, analyse chimique) sont prévus par l'écran, pas
  encore par les règles.
- La reconstruction du mandat est une saisie guidée, pas une lecture automatique de la demande du client.
- Tout ce que la règle ne peut pas trancher sort en arbitrage expert : c'est voulu.

## Licence

Textes, schémas, illustrations, captures et exemples : [CC BY 4.0](LICENSE), Sébastien Oger. Les normes citées
restent la propriété de leurs éditeurs (ASTM International, CSA Group).
