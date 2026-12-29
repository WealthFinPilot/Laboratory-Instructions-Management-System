# Laboratory Instructions Management System

Un moteur de règles qui transforme la demande d'un client en instructions de découpe et d'usinage, chacune appuyée sur sa norme.

Retrouver le projet sur mon portfolio : **[Laboratory Instructions Management System](https://sebastienoger.ca/projets/lims/)**

![L'écran des instructions : l'éprouvette en 3D dans un tube d'acier, ses cotes, les étapes et leurs sources](images/captures/4-instructions.jpeg)

**[Essayer l'application](https://lab-operation-app.sebastienoger.ca/?langue=fr)** ·
**[Explorer les chemins de décision](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/2-constellation.html)** · [English version](README.md)

**17 120 chemins de décision** · **1 812 cas de test** · **16 familles de règles**

## Le problème

Une plaque d'acier destinée à un pont arrive dans un laboratoire d'essais. Pour prouver que l'acier tient ses promesses,
on y usine une petite pièce, puis on la tire jusqu'à la rupture. Cette pièce s'appelle l'*éprouvette*.

![L'éprouvette dessinée dans le bloc d'acier, au quart de son épaisseur](images/illustrations/3-sampling.png)

L'endroit où on la découpe change le résultat. Un acier laminé n'a pas la même résistance en long et en travers ; une
torche altère le métal près du bord. Les normes fixent donc l'endroit, le sens et la taille, dans plusieurs documents qui
renvoient les uns aux autres.

Une éprouvette découpée au mauvais endroit ne se rattrape pas : la matière est partie, il faut une nouvelle pièce, et la
livraison attend.

## La solution

À la réception, l'opérateur décrit la pièce et les essais demandés. Le moteur lit les règles et rend l'une de quatre
réponses :

| Réponse | Ce qu'elle dit | Chemins de décision |
|---|---|---:|
| **Instruction complète** | quoi couper, où, comment, et quel article l'exige | 6 642 |
| **Hors périmètre** | les règles ne couvrent pas ce cas | 5 102 |
| **Information manquante** | ce qui manque, et qui peut le fournir | 5 038 |
| **Arbitrage expert** | la norme laisse un choix à une personne qualifiée | 338 |
| **Total** | | **17 120** |

**10 478 chemins sur 17 120, soit environ 61 %, disent quand s'arrêter, et pourquoi.** Le moteur sait aussi reconnaître
ce à quoi il ne doit pas répondre.

Chaque point lumineux ci-dessous est un chemin de décision complet. L'animation suit une seule demande, question après
question, jusqu'à ce qu'il ne reste qu'un chemin.

[![La constellation des chemins de décision : une demande suivie question après question](images/schemas/2-constellation.gif)](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/2-constellation.html)

**▶ [Ouvrir la constellation interactive](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/2-constellation.html)** : jouez un scénario, tournez la sphère,
sélectionnez un point pour lire son chemin.

L'atelier reçoit un rapport PDF : [voir un exemple, en anglais](exemples/Report-temoin-En.pdf). Le
[récit complet](docs/recit.md) et les [écrans, un par un](docs/ecrans.md) ont leur page.

## Mon rôle

- J'ai isolé l'étape à automatiser, de la demande du client à l'instruction pour l'atelier, et fixé ses limites.
- J'ai jugé les passages et les règles que l'IA proposait, et tranché les points que les normes laissent ouverts.
- J'ai validé les 1 812 cas de test, chacun avec sa réponse attendue, avant que le moteur y passe.
- J'ai testé l'application et l'ai fait corriger.

Claude Code, un agent de programmation, a cherché dans les normes, extrait les passages et écrit le code.
[Comment nous avons travaillé](docs/methode.md). Il n'intervient pas dans les réponses : l'application tourne sans modèle
de langage.

## Comment c'est construit

Les règles vivent dans un classeur Excel, seul endroit où on les modifie. Un programme Python met les arbres de décision à
plat dans une table, une ligne par chemin. Une requête SQL trouve ensuite la ligne qui correspond à la demande : même
demande, même réponse.

Le [schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/4-pipeline-preuve.html) détaille chaque étape.

## Comment c'est vérifié

- **Deux calculs, un seul résultat.** Sur chaque cas de test, la requête SQL et un parcours direct de l'arbre de décision
  doivent donner la même réponse, le même chemin et les mêmes sources.
- **Des contrôles eux-mêmes testés.** Des erreurs sont plantées exprès ; la preuve doit les trouver.
- **Nature des données.** La commande montrée est fictive. Les cas de test couvrent les chemins ; ils ne mesurent pas la
  fréquence réelle de chaque demande.

[Les règles, les chiffres et la preuve en détail](docs/regles.md).

## Limites

- Les règles couvrent la traction et l'impact, pour les normes ASTM et CSA listées dans [la page détaillée](docs/regles.md).
- La demande du client se saisit avec un guide ; elle n'est pas lue automatiquement.
- Les captures montrent des essais de traction ; l'application couvre désormais aussi l'impact.
- Ce dépôt présente le projet. Le code, le classeur et le texte des normes restent privés.

## Contact

[Sébastien Oger sur LinkedIn](https://www.linkedin.com/in/s%C3%A9bastien-oger-49009382)

Textes et images : [CC BY 4.0](LICENSE). Les normes citées appartiennent à leurs éditeurs, ASTM International et CSA Group.
