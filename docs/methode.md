# Construire avec une IA

*English: [method.md](method.md). Retour au [LISEZMOI](../LISEZMOI.md).*

Le projet a été construit avec Claude Code, l'agent de programmation d'Anthropic. La répartition des rôles est fixée
dès le départ : **l'IA cherche, lit, extrait, structure et génère ; l'expert juge**. Il ne recherche ni ne transcrit :
il répond oui, non ou correction. À l'exécution, aucun modèle de langage n'intervient.

## Les règles du jeu

- **Aucune valeur normative sans lecture de la source.** Une cote, une tolérance ou un seuil n'entre dans le
  référentiel qu'après lecture du document de l'édition retenue, citée telle qu'imprimée en page de titre.
- **Séparer ce qui est écrit de ce qui est interprété.** Texte de la norme, interprétation, convention du laboratoire
  et décision validée sont rangés à part ; l'IA propose un passage, seul l'expert juge s'il s'applique.
- **Inconnu ne veut pas dire non.** Une condition sans donnée mène à « information manquante », jamais à un refus.
- **La grille de cas ne vient pas de l'arbre.** Elle est tirée des variables de la norme et de cas réels, puis validée
  par l'expert avant le premier rejeu : sinon l'arbre se prouverait par lui-même.

## Une branche à la fois, le même parcours

Chaque famille de règles suit le même parcours, devenu une procédure réutilisable (un *skill* de Claude Code) :

1. cadrage et contrat de jalon ;
2. lecture ciblée des normes et inventaire des passages ;
3. jeu de variables et grille de cas, validés par l'expert ;
4. extraction des passages et des figures ;
5. règles déterministes dans le référentiel, compilées en table de décision, prouvées équivalentes au filtre SQL ;
6. contre-vérification des extractions par un agent indépendant ;
7. dossiers témoins produits par le filtre, puis clôture.

## Des preuves plutôt que des affirmations

- **Contrats de jalon.** Chaque étape importante a ses critères d'acceptation écrits *avant* le travail. À la clôture,
  un agent évaluateur, qui n'a pas fait le travail et ne reçoit aucun récit, confronte les fichiers aux critères et
  rend un verdict par critère.
- **Contre-vérification.** Un second agent relit les extractions contre les documents d'origine. C'est ainsi qu'on a
  découvert des renvois manqués par la lecture des seuls extraits ; depuis, un renvoi se relève sur le paragraphe
  complet.
- **Journal des décisions.** Chaque arbitrage est daté, numéroté et porte la phrase de l'expert qui l'a tranché. Une
  consigne nouvelle qui contredit une décision passée ne s'applique pas en silence : le conflit est montré, avec les
  cas touchés.
- **Deux calculs, un seul résultat.** La preuve d'équivalence compare deux chemins de calcul distincts sur toute la
  grille, et doit signaler les erreurs qu'on y plante exprès.

## Des garde-fous outillés

- **Publication.** Ce dépôt est généré depuis le dépôt de travail, qui reste privé, à partir d'une liste blanche ; il
  n'est jamais édité à la main. Avant chaque envoi, trois contrôles : une recherche de termes interdits et de texte de
  norme reproduit, une détection de secrets (gitleaks) sur le poste, puis la même dans l'intégration continue.
- **Confirmations.** Les actions irréversibles (envoi, suppression) passent par des *hooks* qui demandent l'accord
  explicite de l'expert.
