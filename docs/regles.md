# Les règles et leur preuve

*English: [rules.md](rules.md). Retour au [LISEZMOI](../LISEZMOI.md).*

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
- **hors branche** (hors périmètre) : le cas sort de ce que les règles couvrent (une autre norme, un autre produit) ;
- **arbitrage expert** : la norme laisse un choix que seule une personne qualifiée peut trancher ; le moteur dit
  pourquoi.

Trois règles de discipline :
- **Inconnu ne veut pas dire non** : une condition sans donnée mène à « information manquante », jamais à un refus.
- **Une donnée qui ne peut pas empêcher l'instruction n'est pas une question** : elle reçoit une valeur par défaut, et
  l'opérateur n'a pas à la saisir.
- **80 %, pas 100 %** : on couvre les cas qui arrivent ; le reste sort en arbitrage expert, avec sa raison.

Chaque point de la constellation ci-dessous est un chemin de décision complet : de la forme du produit et de sa norme
jusqu'à l'éprouvette retenue, ou jusqu'à l'issue qui l'arrête. L'animation suit une demande, question après question.

![Constellation des chemins de décision : une demande suivie question après question](../images/schemas/2-constellation.gif)

**▶ [Ouvrir la constellation interactive](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/2-constellation.html)** : filtrez par essai, tournez la
sphère, sélectionnez un point pour lire son chemin.

## Comment je sais qu'il a raison

Un moteur de décision qui se trompe est pire que pas de moteur : il se trompe avec assurance. La preuve fait donc
partie de la construction.

![Du référentiel au dossier, et la preuve qui court en parallèle](../images/schemas/4-pipeline-preuve.gif)

**▶ [Ouvrir le schéma interactif](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/4-pipeline-preuve.html)** : chaque étape, ce qu'elle lit, ce
qu'elle produit, et où la preuve la recoupe.

- **Un référentiel relationnel, seul lieu d'édition.** Les règles vivent dans un classeur de **27 tables**,
  chacune avec sa clé ; les passages, les décisions et les cas portent mon verdict. Leurs noms disent leur rôle :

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
- **17 120 règles compilées** depuis les arbres : autant de chemins de décision. 10 478 chemins sur 17 120, soit
  environ 61 %, disent quand s'arrêter, et pourquoi : hors périmètre, information manquante ou arbitrage expert.
- **1 812 cas de test**, que j'ai validés avant que le moteur y passe : 1 179 instructions complètes,
  188 informations manquantes, 352 hors branche, 93 arbitrages expert. Cette grille
  est construite pour couvrir les chemins ; elle ne mesure pas la répartition réelle des demandes.
- **185 passages de normes référencés** (désignation, édition, article), 181 jugés à ce jour,
  et les conventions du laboratoire qui en referment les choix.
- **57 tests automatisés** du serveur et de la traduction de l'écran ; les règles, elles, se prouvent sur la grille.

## Ce que ce dépôt ne contient pas

- **Le code.** Le moteur, le filtre, les contrôles et l'application restent privés. Ce dépôt en montre la structure,
  la démarche et le résultat.
- **Le classeur des règles.** Les noms de ses tables et les chemins de décision de la constellation sont montrés ; le
  classeur lui-même, ses passages, ses justifications et ses cas de test restent privés.
- **Le texte des normes.** Les normes ASTM et CSA sont sous licence : le projet cite la désignation, l'édition et
  l'article de chaque passage ; il ne reproduit ni texte ni figure lisible.
- **Les données de clients.** Le mandat montré est fictif.
