# Où il est question de savoir comment passer les ordres aux entités de son équipe et ce qu'il est possible de faire
- le joueur ou la joueuse contrôle une équipe
- une équipe est composée d'un leader et potentiellement d'une ou plusieurs autres entités/mobs
- à tout moment il y a un leader désigné ; si un leader meurt ou est incapacité, un autre mob de l'équipe est désigné comme leader
- si aucun leader ne peut être déterminé, le joueur ne peut plus agir sur le jeu ([R1] est-ce qu'on peut imaginer que cela ne provoque pas la fin de la partie ? par exemple si un robot figurait dans l'équipe doit on attendre qu'il n'ait plus d'ordre à exécuter ? (sous réserve que les conditions d'échec de la mission ne soient pas remplies)) [!!cf. partie Missions]
[R1: à déplacer dans la partie Mob ?]

## Type de commandes
- un leader reçoit des commandes directes (se déplacer d'une case, ouvrir/fermer d'une porte, ...)
[R1] peut on envisager de donner un ordre complexe au leader ?
- les autres entités de l'équipe reçoivent des commandes indirectes par l'intermédiaire du leader
- les commandes indirectes peuvent être de simples (aller à un point de navigation donné) ou complexes (si on détecte un ennemi au cours d'un déplacement on engage le combat, ...)
- une commande peut demander nécessiter un ou plusieurs paramètres
- une commande indirecte peut se répéter ou provoquer une répétition (aller jusqu'à un point P)
- une commande peut être suspendue, annulée ou reprise par l'intervention du leader (une nouvelle commande, ...) ou par un événement extérieur (la détection d'un mob ennemi, ...)
- une commande peut définir une action ou un comportement (le "si on détecte un ennemi...", ...)

## Pile de commandes
- le leader peut passer plusieurs commandes (chaînage) à une entité de son équipe en une action [qui prend plus où moins de temps]
- chaque entité a une limite au nombre de commandes qu'elle peut recevoir et garder en mémoire
- cette limite peut être fixe ou dépendre du stress subi par l'entité
- les commandes en mémoire peuvent être corrompues en fonction du stress subi par l'entité (?)
- l'exécution d'un enchaînement de commande peut être suspendue, annulée ou reprise par l'intervention du leader ou un événement extérieur

## Canal de communication intra-équipe
- les commandes passées par le leader à une entité de l'équipe utilisent un canal de communication (la radio)
- ce canal peut être non fiable (commandes corrompues)
[R1: on pourrait jouer avec le fait que donner n commandes en une action soit beaucoup plus coûteux en temps (et en synchronisation)  que demander n commandes en n actions mais aussi moins fiable... sans parler de la mémoire]
- les entités commandées font un retour sur l'exécution des commandes et leur état [!! cf. partie Communication?]

## Commandes directes
Note : les paramètres entre chevrons sont obligatoires ; les paramètres entre crochets sont optionnels (des chevrons entre crochets indiquent qu'il peut y avoir une valeur par défaut ; si ce n'est pas le cas, le paramètre est obligatoire). "mode spécial" indique que plusieurs actions du joueur ou de la joueuse peuvent être nécessaires.

- déplacement d'une case (une commande par direction)
- ouverture/fermeture d'une porte [direction, si absent, porte la plus proche ?] 
- passage en mode "surveillance" + <direction | position>. déclenche une action gratuite(?) dès qu'un mob/entité ennemi entre dans le cone de vision (cone réduit?).
- définir un point de navigation <identifiant du point> <coordonnées>
- éditer les points de navigation (mode spécial?)
- utiliser un objet de l'inventaire sur soi même <objet>
- utiliser un objet de l'inventaire sur un élément de l'environnement <objet> <direction | position>
- utiliser une arme sur un ennemi [<arme | arme par défaut>] [<ennemi | ennemi par defaut>]
- sélectionner un ennemi (mode spécial?)
- afficher / naviguer dans l'aide (mode spécial)
- passer une commande indirecte

## Commandes indirectes
### simples
- se rendre au point de navigation <identifiant du point>
- suivre une entité <identifiant entité> [<distance>]

### complexes

### Questions ouvertes
Note: @ désigne le leader, les chiffres une entité de l'équipe. s un mob ennemi; # un couloir, . une case libre d'une pièce, + - | des murs

#### Déplacements et point de navigation
- Objectif : pouvoir dire qu'un déplacement est fini sans pour autant que l'entité (ou les entités commandées) soit précisément sur la case indiquée.
- pouvoir préciser un décalage par rapport au point de navigation

#### Couloirs et déplacements
- Objectif : @, 1, 2, 3 doivent atteindre la pièce à droite
```
                +-----
                |.....
3##@#2#1#########.....
                |.....
                +-----
```
- Est-il possible de passer des actions de groupes ?
- commande(s) communiquée(s) à 1+ membre de l'équipe.
- exemple : commande de création de groupe puis commande(s) à communiquer au groupe
- pouvoir enchaîner des actions de groupes avec des actions individuelles ciblées ? (ex: après que le groupe soit arrivé dans la pièce de droite, 1 va à un point de navigation et 2 à un autre
- le leader peut il faire partie d'un groupe ? (rejoint aussi la question des commandes indirectes pour le leader)
- peut on indiquer que les distances entre entités soient conservées (ce qui veut dire que les entités plus rapides s'adaptent au rythme de la plus lente)

#### Entrée dans une pièce
- Objectif : 1 (ou 1 et 2) élimine(nt) les mobs de la pièce de droite
- Equipement : 1 et 2 ont des armes de point et 1 une grenade offensive. La porte ne peut être détruite avec une arme de point)

```
......|....
..1...|...s
......x...s
...2..|...s
......|....
......+----
.....@.....
```
- comment enchaîner les actions ? (1 et 2 s'approchent de la porte; 1 prépare une grenade ; 2 ouvre la porte ; 1 lance la grenade ; 2 ferme la porte
- comment synchroniser tout ça ?
- exemple : Supposons qu'on utilise un nombre d'actions disponibles par phase pour chaque perso.

Si c'est continu on se moque d'anticiper de la réserve d'actions disponibles par chaque personne pour cette phase. Après tout, les actions seront effectuées quand chacun pourra le       faire. (personnellement, j'aime bien cette approche mais je pense que ça oriente le jeu pour une résolution des actions en simultané.)
Si on s'attache vraiment à la notion de phase (ou tour) avec une initiative propre à chacun tout en sachant que 1 et 2 disposent de 4 PA par tour; qu'ouvrir et fermer une porte coutent  1 PA, que lancer une grenade coute 2 PA et que préparer la grenade coute 3 PA.
On peut anticiper que 2 aura tout intérêt à attendre le prochain tour avant d'ouvrir la porte sinon on pourrait avoir une situation comme ça
```
## Debut tour ## (on considère 1 et 2 placés)
1(4PA) : prépare la grenade (ok, reste 1 PA)
2(4PA) : ouvre la porte (ok, reste 3 PA)
1(1PA) : amorce son mouvement de lancer (qui sera continué au tour suivant)
....
## Debut du tour suivant ##
La porte est ouverte, les stealers en profite pour sortir et agir...
1(4PA) : !!! too late !!!
```

#### Protection
- A : un personnage à protéger
- E : le point d'extraction où doit se trouver A pour remplir la mission
- Objectif : Ammener A au point d'extraction E en maintenant la formation 1, 2, 3, A
```
....................
..............@.....
....................
.......1.A.2........
....................
.........3..........
....................
....................
.........E..........
....................
```

#### Protection, variation
- Objectif : Ammener A au point d'extraction E le plus vite possible. Mission suicide, la partie est gagnée si A atteint E quelque soit les pertes chez les marines.

```
....................
..............@.....
....................
.......1.A.2........
....................
.........3..........
....................
.s............s.....
..s......E......s...
...s.........s......
```

- Comment exprimer la spécificité de la situation (tirer sur les ennemis mais ne PAS rompre la formation) ?

#### Distance
- T : un terminal de contrôle
- la porte en face de @ est non destructible et verrouillée
- Objectif : 1 doit utiliser le terminal T pour déverrouiller la porte en face de @

```
....|.......|.......
....+---x---+.......
........@...........
....................
------------x-------
....................
.+---+..............
.|...x.......1T.....
.+---+..............
```

- peut on utiliser la position relative d'un élément du décours quand c'est possible ?
- ex: :1<utilise>T<ouvrir>@X
- Note: ça sous entend que les actions disponibles sur un terminal soient connues ?
- il faut pouvoir détecter les ambigüités et avertir le joueur

#### En position
- Objectif : demande à 1 de rejoindre @

```
....|.......|.......
....+---x---+.......
........@...........
....................
------------x-------
....................
.+---+..............
.|...x.......1T.....
.+---+..............
```

- on fixe un point de navigation entre 1 et @, soit on a un mécanisme qui permet de cibler à grosses mailles un élément du décors (rejoindre @ en ouvrant la porte qui se trouve sur le chemin ?)

### Instructions conditionnelles
- Est-il possible de spécifier un comportement suivant certaines conditions ? Px les priorités, X un point de navigation de retraite
```
P0:
IF hurt(badly) {
   IF item(medkit) THEN use(medkit)
   ELSE goto X
   IF spot(foes) THEN shootWhileMoving(nearest foe)
}

P1:
IF spot(foes) THEN engage(nearest foe)
```


