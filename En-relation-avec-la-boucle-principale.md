# Où il est question d'orchestration

## Vocabulaire
- une partie de SpaceBanner se déroule en une ou plusieurs manches
- une manche est l'enchaînement d'un ensemble de misisons dans un vaisseau donné par une équipe donnée qui se solde par un succès (et conduit à une nouvelle manche) ou un échec (et signifie la fin de la partie)
- l'historique de jeu comprend les informations sur le déroulement des manches, de l'état de l'équipe actuelle, ...
<br/>[R1: la partie qui suit décrit le cas "résolution non simultanée des actions"
- une phase de jeu contient les actions qui se déroulent dans une tranche de temps donnée
- une phase est découpée en tours
- le nombre de tours dans une phase est déterminé dynamiquement (cf. déroulé d'une phase)
- un tour est une durée insécable de temps
- une action peut consommer un ou plusieurs tours entre son déclenchement et son exécution
- une action peut s'exécuter sur plusieurs tours (voire plusieurs phases)

## Boucle principale (old school fashion)

1. Initialisation d'une manche
- attribution d'un ensemble de mission [peut dépendre de l'équipe existante et de l'historique de jeu]
- création du vaisseau [dépend des missions]
<br/>[R1: les missions ont sans doute un impact sur la géométrie du vaisseau et doivent passer un ensemble de conditions au générateur de terrain (ex: "s'enfuir par des capsules de survie" ou "faire sauter la salle des machines". A moins d'imaginer l'autre sens ? ]
- placement du mobilier [dépend du vaisseau et des missions]
- création ou adaptation de l'équipe [dépend des missions] et choix du leader 
<br/>[R1: en cas d'adaptation, on peut imaginer remplacer une entité de l'équipe existante par une autre nécessaire à l'accomplissement d'une mission]
- création des mobs [dépend des missions]
- placement des entités mobs, équipes [dépend des missions et du vaisseau]
- alimentation de la mémoire des entités (mob, équipe, ...) [une partie des plans du vaisseau est elle connue avant le début de la manche]

2. pré-calculs [éventuels]
- éclairage
- plus courts chemins (nav-mesh, ...) [note: choisir une structure qui permette la mise à jour dynamique si on opte pour la destruction / création de structures]
- ...(?)

3. Boucle de déroulement d'une manche

4. Boucle de déroulement d'une phase
- Pour chaque entité, déterminer le ou les tours durant lesquels elle agit (mode Shadowrun) (on obtient le séquencement de la phase en tours)

5. Boucle de déroulement d'un tour
- déterminer l'ordre d'activation des entités prenant part à ce tour (départage ex-aequo sur une caractéristique ou un autre critère?), prise en compte éventuelle des actions dont le déclenchement a été différé dans cette liste
<br/>[R1: cas des actions différée à creuser]

6. Boucle sur entité (où déclenchement différé?)
- mise à jour des informations perçues par l'entité
- déterminer l'action que souhaite réaliser l'entité
..- le leader attend une interaction avec le joueur [pause dans le déroulement du jeu]
..- un équipier consulte ses structures internes pour déterminer l'action qu'il doit faire (behavior tree, pile, ...+ mémoire + état)
..- un mob interroge son A.I. pour savoir ce qu'il doit faire (behavior tree, ... + mémoire + état)
- l'action est résolue si elle a un déclenchement immédiat (si l'action ne consomme qu'un tour) et est programmée pour un tour donné si elle est différée
- résolution des communications (ex: commandes indirectes, retour de comm' équipe vers leader ou les mobs entre eux) prise en compte des altérations possibles dues au brouillage, perte, stress avant mise à jour des structures internes des entités commandées
</br>[R1: communications avant, apres ou les deux suivant les cas ?]
- si l'action a un effet *perceptible* dans le tour, mise à jour des structures internes du vaisseau, impact éclairage, etc.
