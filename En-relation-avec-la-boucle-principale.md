# Où il est question d'orchestration

liens avec:
- [Vocabulaire](https://github.com/hern42/SpaceBanner/wiki/Vocabulaire)

## Vocabulaire
[R1: faire une page dédiée]
- une partie de SpaceBanner se déroule en une ou plusieurs manches
- une manche est l'enchaînement d'un ensemble de missions dans un vaisseau donné par une équipe donnée qui se solde par un succès (et conduit à une nouvelle manche) ou un échec (et signifie la fin de la partie)
- l'historique de jeu comprend les informations sur le déroulement des manches, de l'état de l'équipe actuelle, ...
<br/>[R1: la partie qui suit décrit le cas "résolution non simultanée des actions"
- une phase de jeu contient les actions qui se déroulent dans une tranche de temps donnée
- une phase est découpée en tours
- le nombre de tours dans une phase est déterminé dynamiquement (cf. déroulé d'une phase)
- un tour est une durée insécable de temps
- une action peut consommer un ou plusieurs tours entre son déclenchement et son exécution
- une action peut s'exécuter sur plusieurs tours (voire plusieurs phases)

## Mode Shadowrun(tm) de détermination des actions
- chaque tour d'une phase porte un numéro supérieur ou égal à 0
- les tours sont résolus dans l'ordre décroissant de leur numéro.
- Au début de chaque phase, on détermine pour chaque entité le numéro maximal du tour durant lequel elle agit suivant ses caractéristiques (+équipement) (Tmax)
- l'entité pourra agit n+1 fois durant cette phase avec n = Tmax \ 10
- l'entité agira aux tours t = Tmax - 10k avec k [0 .. n]
- le dernier tour d'une phase porte le numéro 0

Ex: une entité W très rapide détermine un Tmax = 31, elle pourra agir aux tours 31, 21, 11 et 1 alors qu'une autre entité Z plus lente détermine un Tmax = 7 et n'agira qu'en 7. Si on ne considère que ces 2 entités, la résolution des actions se fera dans l'ordre des tours : 31(W), 21(W), 11(W), 7(Z) et 1(W)

## Actions à déclenchement différé
Il y a deux types d'actions différées :
- les actions qui réclament un investissement en temps de l'**entité**
  - elle consomme les tours durant lesquels l'entité est active
  - ex: E agit en 14 et 4 durant cette phase; en 14 elle souhaite hacker un terminal pour ouvrir une porte, l'action prend 3 tours "entité". Ses tours 14 et 4 de cette phase son consommés, l'action arrivera à terme durant le premier tour durant lequel E pourra agir de la phase suivante (et consommera ce tour).
- les actions qui réclament un investissement en temps de **jeu**
  - elle consomme les tours suivant leur numéro d'ordre (décroissant)
  - ex: E agit en 14 et 4 durant cette phase; en 14 elle déclenche l'explosion d'une mine à retardement qui mettra 3 tours "de jeu". La mine explosera au tour 12 (priorité minimale en cas d'ex-aequo?). Du point de vu de la mine, les tours 14, 13 et 12 ont été consommés.
  - en cas de débordement sur la phase suivante (ex: choix d'une action A consommant 4 tours de jeu au tour 1 d'une phase), le décompte sur la phase suivante commencera à partir du tour max des Tmax des entités (ex: si durant la phase suivante le max des Tmax est 45, l'action A arrivera à terme au tour 44. Les tours 1 et 0 de la phase précédente ont été consommés ainsi que les tours 45 et 44 de cette phase).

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
- déterminer l'ordre d'activation des entités prenant part à ce tour (départage ex-aequo sur une caractéristique ou un autre critère?), prise en compte éventuelle "nouvelle(s)" entité(s) ayant des actions dont le déclenchement est différé dans cette liste
  - ex: une entité E déclenche une mine à retardement M. M doit être considéré comme une entité et insérée dans le séquencement des tours à l'indice du tour où elle explosera.
<br/>[R1: ça signifie que tout objet qui pourra être activé sans être rattaché à un mob ou quelqu'un de l'équipe -- en bref, s'il dispose d'une autonomie -- doit aussi être une entité]

6. Boucle sur entités (+ déclenchement différé?)
- mise à jour des informations perçues par l'entité
- si l'entité a une action à déclenchement différé en instance, 
  - vérification si ce tour est celui ou l'action différée doit être déclenchée (ex: E agit au tour 31, 21 et 11; au tour 31 elle opte pour une action A qui consomme 2 tours; A 
  - vérification de la possibilité d'exécution de l'action (si l'entité portant l'action n'est plus en mesure d'agir ou si une des pré-conditions de l'action n'est plus remplie ex: il ne fallait pas bouger mais l'entité a du se déplacer, ...) 
  - exécution de l'action
  - saut à "si l'action a un effet *perceptible*..."
- sinon (l'entité n'a pas une action différée devant s'exécuter)
- déterminer l'action que souhaite réaliser l'entité (action forcée si déclenchement différé à ce stade)
  - le leader attend une interaction avec le joueur [pause dans le déroulement du jeu]
  - un équipier consulte ses structures internes pour déterminer l'action qu'il doit faire (behavior tree, pile, ...+ mémoire + état)
  - un mob interroge son A.I. pour savoir ce qu'il doit faire (behavior tree, ... + mémoire + état)
- l'action est exécutée si elle a un déclenchement immédiat (si l'action ne consomme qu'un tour) et est programmée pour un tour donné si elle est différée
- à l'exécution de l'action, activation d'éventuels déclencheurs (cf. Missions)
- si action différée, mise à jour de la structure portant le séquencement des tours de cette phase
- résolution des communications (ex: commandes indirectes, retour de comm' équipe vers leader ou les mobs entre eux) prise en compte des altérations possibles dues au brouillage, perte, stress avant mise à jour des structures internes des entités commandées
</br>[R1: communications avant, apres ou les deux suivant les cas ?]
</br>[R1: on considère que les communications sont synchrones ? 
- si l'action a un effet *perceptible* dans le tour, mise à jour des structures internes du vaisseau, impact éclairage, etc.

