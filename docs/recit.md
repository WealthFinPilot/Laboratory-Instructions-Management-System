# Le récit : d'un morceau d'acier à une instruction

*English: [story.md](story.md). Retour au [LISEZMOI](../LISEZMOI.md).*

## Un morceau d'acier arrive au laboratoire

Une entreprise fabrique des plaques d'acier pour un pont, ou des poutres pour un bâtiment. Avant de livrer, elle doit
prouver que son acier tient ce qu'il promet. Pour le savoir, on en casse un morceau : c'est le métier d'un
laboratoire d'**essais destructifs**.

| ![Des coupons de formes variées : cornière, barre, tube, plaque](../images/illustrations/1-coupon.png) | ![Une éprouvette ronde, en forme d'haltère](../images/illustrations/2-specimen.png) | ![L'éprouvette placée dans l'épaisseur du coupon, au quart de l'épaisseur](../images/illustrations/3-sampling.png) |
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

| ![Le laminage : la plaque passe sous un rouleau](../images/illustrations/4-rolling.png) | ![Sens long : dans le sens du laminage](../images/illustrations/5-longitudinal.png) | ![Sens travers : en travers du laminage](../images/illustrations/6-transverse.png) |
|:---:|:---:|:---:|
| **Le laminage** | **Sens long** | **Sens travers** |

| ![Un chalumeau](../images/illustrations/7-torch.png) | ![La bande chauffée par la coupe, à retirer avant l'usinage](../images/illustrations/8-torch-cut-edge.png) |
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
ces décisions dessinent des milliers de scénarios : le moteur en recense 17 120.

Il y a de quoi se tromper, même pour un expert. Et un laboratoire **accrédité**, audité sur sa capacité à appliquer
les normes à la lettre, n'a pas droit à l'erreur : son rapport engage sa signature, et le client s'en sert pour livrer.

La bonne nouvelle : ce travail colossal est **déterministe**. Pour un même coupon et une même demande, les normes
donnent toujours la même réponse, à condition de les lire toutes, dans le bon ordre, sans oublier une ligne. Une
machine le fait mieux qu'une personne pressée, pourvu que les règles lui aient été écrites, une par une. C'est l'objet
de ce projet.

## Où le projet intervient

Dans un laboratoire, une demande traverse plusieurs étapes : la réception, la traduction de la demande en consignes
techniques, la préparation des éprouvettes, l'essai, le rapport. Le projet en isole un maillon, la **traduction
métier** : passer de « voici mon coupon et ce que je veux » à « voici quoi couper, où, et pourquoi ».

![La chaîne d'opérations du laboratoire, de la demande au rapport](../images/schemas/1-chaine-operations.gif)

**▶ [Ouvrir le schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/1-chaine-operations.html)** : survolez ou sélectionnez une étape
pour voir ce qu'elle reçoit et ce qu'elle produit.

La rangée du milieu est le maillon que le projet automatise ; la ligne pointillée, le trajet physique du coupon. Le
coupon et l'information ne voyagent pas ensemble : le coupon peut arriver à n'importe quelle étape jusqu'à la
traduction métier, l'information arrive au compte-gouttes.
