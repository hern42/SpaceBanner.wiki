# Où on décrit les différents objets et leurs interactions
- **ATTENTION:** En chantier, partie TRES instable. Premier jet (ne tirez pas sur l'ambulance s'il y a des approches invraisemblables).

## Problématiques
- Un vaisseau est composé d'1 à n niveaux
- Les niveaux d'un vaisseau sont interconnectés (au moins 2 à 2) via des cellules spéciales (cf. ci-après)
- Un niveau représente une surface de jeu
- Un niveau niveau est découpé en cellules arrangées dans un tableau à 2 dimensions
- Une cellule est la plus petite unité spatiale du vaisseau.
- Une cellule est identifiée par son niveau et ses coordonnées (x, y)

### Périmètre d'une cellule
- cf. problématique cellule "généraliste"/"spécialisée"
- Pour une zone spatiale définie par un niveau et un couple coordonnées (x, y) on doit pouvoir déterminer :
- son type (couloir, pièce, vide)
    - si elle peut être la cible ou la source d'un déplacement
    - la liste des objets qu'elle contient
    - un lien vers une entité (une créature ou un membre de l'équipe du joueur) qui est présente sur cette case
    - la quantité de lumière qu'elle reçoit
    - les sources lumineuses qui contribuent à l'éclairage de la cellule
- la quantité de chaleur dégagée (pour les entités qui utilisent une vision thermique)
    - les informations nécessaires pour le calcul des plus courts chemin (s'il y a des pré-calculs par exemple)
    - ...
- des déclencheurs, une liste de callback enregistré par des clients pour détecter un événement particulier (ex: si une entité se déplace sur cette case alors appelé    telle fonction de tel objet)

    - L'objectif est de trouver quelle est la modélisation qui offre le plus de performance, le plus d'évolutions possibles (ajout de nouvelle valeur, ...) tout en maintenant le plus de lisibilité possible. Le point le moins important étant l'espace mémoire consommé (dans la limite du raisonnable sachant qu'un niveau ne devrait pas dépasser  200x200 cellules)
    - **Question :** est-ce qu'il vaut mieux une cellule "généraliste" qui porte toutes ces informations (et qui sera donc accéder par des parties métier complètement différente (IA, représentation graphique, calcul dynamique de l'éclairage, du bruit, etc.) ou au contraire éclater ces informations dans des tableaux (ou autres) spécifiques?

## Point d'entrée

### Spacebanner
- Le point d'entrée dans le jeu

#### Permet de:
- charger les paramètres globaux
- créer l'IHM qui permettra au joueur de contrôler le jeu
- instancier le moteur graphique (à partir des paramètres chargés)
- créer une partie (le chargement de l'historique ou la reprise sont gérer dans Partie) ?

#### Est composé de:
- 1 IHM
- 1 Moteur graphique
- 1 Partie

## Outillage/Tools

### Paramètres/Parameters

#### Permet de:
- Charger les définis dans des fichiers XML(?)
- Sauvegarder les modifications
#### Est composé de:
- ...

### Misc
- (à définir)

#### Permet de:
- f( x réel [xmin ; xmax], nombre de blocs) = y (entier, [0 ; nb blocs -1])
#### Est composé de:
- ...

## Partie Métier
- la modélisation du monde

### Partie/Game
- Une partie de SpaceBanner.

#### Permet de:
- débuter une partie
- quitter une partie
- demander le chargement des informations sauvegarder (historique, partie courante)
- dérouler un tutoriel (ou une série de ...)
- dérouler la boucle la plus externe d'enchaînement des manches
- effectuer les pré-calculs nécessaires (ex: éclairage, ...)
- demander le chargement des ressources décrites dans des fichiers de configuration
- initialiser les variables globales
- demander la construction d'une manche

#### Est composé de:
- une manche active (ou en passe d'être activée)
- l'historique des manches jouées
- connaitre la dernière équipe (à passer au moteur de création de la prochaine manche)
- un moteur graphique
- une IHM

### Manche/Round
- Une manche d'une partie

#### Permet de:
- détecter l'échec ou le succès de cette manche
  - de contrôler l'état des missions
    - de contrôler une fin de partie sur la destruction de l'équipe du joueur
    - d'effectuer les pré-calculs spécifique à la manche courante
    - exécuter la boucle principale de déroulement d'une manche
    - remonter les informations nécessaires à la mise à jour de l'historique de jeu en fin de manche

#### Est composé de:
- 1 .. n communautés participant à cette manche
- du vaisseau représentant le monde de cette manche
- d'une structure de pilotage des missions de la manche
<br/>[R1: généralisation de vaisseau à terrain au cas où ?]

### Vaisseau/Ship
- Comprend l'intégralité des structures qui décrivent physiquement le monde de la manche.
#### Permet de:
- contrôler le monde du jeu
#### Est composé de:
- 1 .. n niveaux
- de la description des liens entre les niveaux

### Niveau
- Représentation de la structure physique d'un niveau du vaisseau.

#### Permet de:
- accéder à une cellule (emplacement physique) (sous entendu pour en connaitre le contenu, pour l'affichage, ...)
- connaître les points de passage d'un niveau à un autre
- connaître la liste des entités présentes dans ce niveau

#### Est composé de:
- 1 .. n pièces [room]
- 1 .. n couloirs [corridor]
- la description/localisation des zones spéciales (missions, ...)
- 1 .. n cellules réparties dans une grille (note: le niveau le plus bas de description)
<br/>[R1: 2D? ou on a une structure 3D avec toutes les grilles qui se superposes : éclairage, bruit, mobilier, entité, plus court chemin, ... ? Point de vue espace mémoire c'est pas brillant mais est-ce que ça ne rend pas le tout plus lisible que de coller ça dans une cellule ? ]
- ??? des tableaux séparés pour l'éclairage, ... <br/>[R1: cf point précédent sur la grille de cellule]

### Cellule/Cell
- la plus petite unité "physique". Identifie une position précise et indivisible dans l'espace du vaisseau

#### Permet de:
- connaitre précisément ce qui est porté dans une zone d'espace insécable (à ventiler si les informations sont réparties dans plusieurs tableaux (éclairage, ...)
- de mettre à jour la valeur total de l'éclairage reçu par la cellule en fonction des sources qui contribuent (ajoute (source, valeur contribution)->maj somme des contributions; retrait(source)->maj somme des contributions)

#### Est composé de:
- un type : pièce, couloir ou vide
- un flag libre (la cellule peut être la cible d'un mouvement)
- un indicateur de restriction de mouvement à un type d'entité donné
- une pénalité de mouvement (si la cellule contient des débris ou quelque chose qui rend le mouvement moins aisé que sur une cellule "normale")
- la valeur de l'éclairage reçu par la cellule
<br/>[R1: il faut optimiser le stockage, et l'accès à la valeur de chaque source]
- la liste des sources qui participe à l'éclairage et leur contribution ? (pour faciliter le recalcul dynamique)
- d'un lien vers l'entité qui occupe la cellule
- du mobilier
- des objets
- de déclencheurs (en cas de mouvement vers la cellule et/ou hors de la cellule par exemple) ?
- du niveau de bruit
- ... de tout ce qui est lié à l'espace ciblé par la cellule)
<br/>[R1: hashtable/dictionnaire des informations disponibles <- moins efficace qu'un accès direct mais plus propre ?]
- d'un lien potentiel vers une cellule d'un autre niveau
<br/>[R1: problématique :
- ensemble des niveaux d'une vaisseau regroupés dans un tableau en 3 dimensions (avantages / inconvénients?)
- comment gérer les conduits d'aération ? 
Sans doute plus pratique d'avoir des tableaux séparés]
- d'un témoin par entité qui indique si celle ci connait la cellule (permet de ne pas dupliquer la structure complète)
<br/>[R1: dupliquer la structure vaisseau vers une nouvelle structure mémoire dont les cellules seraient simplifiées (on savoir si la cellule est connue ou pas par l'entité)]

### Mémoire/Memory
- objet ou simplement méthodes d'accès ?

#### Permet de:
- filtrer l'accès à l'ensemble des informations perçues des niveaux d'un vaisseau sur ce qui est accessible pour une communauté 
- filtrer l'accès à l'ensemble des informations perçues des niveaux d'un vaisseau sur ce qui est accessible pour une entité 
<br/>[R1: à fusionner ? deux résultats différents ?]

#### Est composé de:
- un lien sur le vaisseau

### Missions
- structure de contrôle et pilotage des missions d'une manche

#### Permet de:
- contrôler le déroulement des missions, leur succès ou leur échec

#### Est composé de:
- Mission
- d'un moyen de traiter le langage de description d'ordonnancement des missions (?)

### Mission
- une mission

####Permet de:
- Vérifier les conditions de son succès ou de son échec
- remonter au niveau supérieur un changement majeur d'état (échec ou réalisation) ?
<br/>[R1: traitement synchrone (on prévient tout de suite le niveau supérieur) ou asynchrone (le niveau supérieur viendra interroger la mission à un moment pour connaitre son état??]
Est composé de:
- conditions de réalisation et/ou d'échec
- de la liste des structures physique sur lesquelles la mission porte (entité(s), pièce(s)/couloir(s), mobilier)
- d'un point d'entrée (déclencheur) qui vérifie son état

### Communauté/Community
- gestion de groupe

#### Permet de:
- contrôler certains paramètres partagés par le groupe
- d'accéder aux informations connues par l'ensemble des entités de la communauté
- de contrôler les canaux d'information intra-communautaire
- d'accéder aux entités qui la compose
- savoir quels sont les membres actifs (et ceux détruits) de cette communauté

#### Est composé de:
- de 1 à n entités
- de 0 à n canaux de communication
- d'une mémoire de l'espace physique qui a été perçu par la communauté
<br/>[R1: obligatoire ou non ? ]
- de déclencheurs ? (ex: destruction d'une communauté ?)

### Entité/Entity
- une entité agissante dans le vaisseau

#### Permet de:
- agir sur le monde
- décider d'une action ou suite d'actions à entreprendre (IA)
- exécuter un ordre
- signaler un changement d'état
- communiquer
- savoir à quelle communauté elle appartient

#### Est composé de:
- d'un point d'entrée pour exécuter une action
- d'un point d'entrée pour planifier une ou plusieurs actions
- d'un lien vers sa communauté
- caractéristiques (HP, ...)
- membres (bras, ...)
- d'armes (lien sur objet actif ou membre)
- canaux de communication
- sens (vision, vision thermique, ...)
- d'une mémoire (?)
<br/>[R1: attention, un sens pourra être lié à membre (ex:tête) ou un objet (ex:détecteur de mvts))
- objets (non activés / l'inventaire)
- objets portés (et donc activés)
<br/>[R1: distinction utile sur objets ?]

### Marines
- spécialisation de Entité

### Alien
- spécialisation de Entité

## Contrôleur

### IHM/HMI
- c'est à travers elle que le joueur interagit avec le jeu

#### Permet de:
- interagir avec le monde et demander l'affichage suivant les actions du joueur
- contrôler le passage d'un état de l'ihm à un autre (init: début de partie/tuto ; en jeu ?)
<br/>[R1: le point d'entrée reste spacebanner.py et pas l'ihm]
- bloquer en attente d'une action du joueur
<br/>[R1: avec possibilité d'un délai d'expiration]

#### Est composé de:
<br/>[R1: dépendance avec les ncurses qui assurent à la fois la partie graphique ET la partie saisie]

## IHM

### IHMGate (façade)
- point d'entrée de la partie IHM

#### Permet de de:
- gérer les interactions avec le joueur en fonction de l'état de l'IHM en fonction du contexte courant (ex: on est dans le cas d'une commande indirecte, d'une définition de point de navigation, ...) 
<br/>[R1: est-ce qu'on a besoin de cette information ici ? Est-ce que sous couvert de permettre le raccordement à SDL par exemple, on est pas en pleine usine à gaz ?...]

#### Est composé de:
- un lien vers l'objet qui porte la méthode interne du jeu (si callback)
- un lien vers la GraphicGate pour contrôler l'affichage au besoin (ex: affichage au fur et à mesure pour commandes indirectes)
<br/>[R1: callback sur demande d'action du joueur ? Sois on a l'action et on la communique soit expiration d'un délai]

### IHMGateCScr

## Graphique

### GraphicGate (façade)
- point d'entrée de la partie graphique.

#### Permet de:
- demander l'affichage d'informations à l'écran (tout ou partie)
- récupérer les informations de la partie métier pour les communiquer au moteur graphique
- convertir les informations "métier" dans informations graphiques
- demander l'initialisation du moteur graphique

#### Est composé de:
- un écran
<br/>[R1: GraphicGate généraliste, héritage pour les versions spécifiques ex: GraphicGateCScr]

### Ecran/Screen
- gestion d'un écran. L'écran est découpé en sections/zones dédiés à un type d'affichage (carte principale, messages, statuts, ...)

#### Permet de:
- de gérer chaque zone (alimentation d'informations, demande de rafraîchissement, ...)

#### Est composé de:
- ...

### CurseScr
- gestion d'un écran avec ncurses

#### Permet de:
- rafraîchir une portion de l'écran
- d'alimenter les zones graphiques (carte, messages, statuts, ...)

#### Est composé de:
- 1 .. n zones graphiques
