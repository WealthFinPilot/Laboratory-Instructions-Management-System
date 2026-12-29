# L'application, écran par écran

*English: [screens.md](screens.md). Retour au [LISEZMOI](../LISEZMOI.md).*

## L'outil en usage



L'application tourne dans le navigateur, sur la tablette du poste de réception, en français ou en anglais. Les
captures suivent un mandat fictif, c'est-à-dire une commande de client : trois coupons (une plaque, un tube, une
poutre en H) et quatre essais de traction. Elles datent d'avant l'essai d'impact, que le moteur couvre désormais.

![Réception : la forme de chaque coupon et le colis reconstitué](../images/captures/1-receiving.jpeg)

**1. Réception.** L'opérateur décrit ce qu'il a sous les yeux, dans l'ordre où il l'observe : le colis, puis chaque
coupon (sa forme, ses cotes, son matériau), puis les essais demandés. Si la demande du client est complète, l'écran la
**contrôle** ; sinon, il la **complète** : le coupon répond à ce que le client n'a pas dit, et on ne demande au client
que ce que le coupon ne peut pas dire.

| ![Coupons : coulée, matériau, cotes et paramètres de chaque coupon](../images/captures/2-coupons.jpeg) | ![Essais : pour chaque coupon, la méthode, le nombre d'éprouvettes et leur sens](../images/captures/3-tests.jpeg) |
|:---:|:---:|
| **2. Coupons** | **3. Essais** |

**2 et 3. Coupons et essais.** Pour chaque coupon : sa coulée (le lot de fabrication de l'acier), son matériau, ses
cotes ; puis, pour chaque essai, la norme d'essai, le nombre d'éprouvettes et leur sens.

![Instruction : vue 3D du prélèvement, contrôle de l'éprouvette, plan d'extraction et d'usinage, sources](../images/captures/4-instructions.jpeg)

**4. Instruction.** Pour chaque couple coupon × essai, le moteur rend sa réponse : une vue 3D de l'éprouvette dans le
coupon, son esquisse cotée, les consignes de découpe et d'usinage, et l'article de norme derrière chacune. Le tout
part à l'atelier dans un rapport PDF.

![Canva : une éprouvette affinée à la main, sans relancer le mandat](../images/captures/5-canva.jpeg)

**Canva.** Un écran pour affiner un seul essai à la main, sans relancer tout le mandat : le même moteur tranche, et
une correction faite sur un coupon se reporte à tous ses essais, après confirmation.

![L'application : de la tablette de réception au rapport pour l'atelier](../images/schemas/3-reception.gif)

**▶ [Ouvrir le schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/3-reception.html)** : les quatre étapes de la saisie, ce que le
serveur calcule à chacune, et ce qui est enregistré.

## Exemple de sortie

[Le rapport d'instruction du mandat fictif (PDF)](../exemples/Report-temoin-En.pdf), produit par l'application : ce que
reçoit l'atelier, pour le mandat des captures. En tête, l'état du mandat ; puis, coupon par coupon, l'éprouvette à
préparer, ses consignes, ses cotes et ses sources. Il est en anglais, comme les captures (l'application l'écrit aussi
en français), et cite les normes sans en reproduire les figures.
