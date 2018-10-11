# Où il est question de fin de partie

- une partie de SpaceBanner se définit par une succession de niveaux applicatifs[R1: un meilleur terme?]
- un niveau applicatif est composé par un vaisseau (un ensemble de cartes interconnectées, du mobilier, ...(?)), une équipe contrôlée par un humain, un ensemble d'entités ennemies, des zones d'insertion (des entités de l'équipe, ou des mobs) [R1: déplacer la définition de ces zones au niveau des missions], un ensemble de missions
- un enchaînement de missions peut contenir des séquences de missions suivant un déroulé chronologique (synchrones) et/ou des missions pouvant être réalisée sans ordre précis (asynchrones)
- le succès d'une partie est contrôlé par un critère conditionnel portant sur le succès de tout ou partie des missions obligatoires qui la composent (ex: succès si (mission 1 et mission 2 OK) ou (mission 3 OK))
- une mission peut être facultative ou obligatoire
- si une mission obligatoire échoue, la partie est terminée (non terminée ne signifie pas obligatoirement échouée, cf. critère conditionnel)

## Base d'une mission
Note: dans le sens "asset"
- une mission peut s'appuyer sur un ou plusieurs espace physique du vaisseau (ex: des capsules de sauvetage situées dans différentes carte du vaisseau)
- une zone physique définie par une mission peut être une pièce ou un ensemble de cases d'une carte du vaisseau
- une mission peut s'appuyer sur un ou plusieurs éléments de mobilier du vaisseau (ex: un terminal)
- une mission peut s'appuyer sur une ou plusieurs entités (un mob particulier, un membre de l'équipe, ...)
- une mission peut s'appuyer sur un ou plusieurs objets (cf. ex. lance flammes)
- ces appuis peuvent être cumulatifs (ex: une entité dans une zone donnée)

## Type de missions
- atteindre une zone donnée
- atteindre une zone donnée avec n entités
- détruire une ou plusieurs entités (mob, mobilier, ...)
- survivre plus de n tours
- effectuer une action sur une ou plusieurs entités (cas général de "détruire une ou plusieurs entités" ?) (déverrouiller une porte via un terminal)
- effectuer une action dans une ou plusieurs zones données (ex: actionner lance flammes dans la pièce p)

## TECH: Mécanisme de contrôle
L'état d'une mission peut être ;
- testé en fin de tour sur le test d'un ensemble de conditions définies par la mission (si le lance flammes est détruit, la mission "actionner le l.f. dans la pièce p" a échoué)
- associé à un déclencheur lui même relié à un objet (ex: la mission "actionner lance flammes..." positionne un déclencheur sur le lance-flammes avec comme activateur "détruit" et "utiliser".)
- associé à un déclencheur sur une zone (une entité qui se place sur une case d'une zone active le déclencheur associé (ex: au moins 3 marines dans la zone A. Chaque fois qu'une entité se positionne sur une case de la zone A, le déclencheur est activé et il teste si la condition est "3 marines" dans la zone est remplie. Note: dans ce même exemple, on pourra avoir un déclencheur sur la mort d'une entité de l'équipe... dès qu'il reste moins de 3 entités dans celle-ci la mission échoue)
