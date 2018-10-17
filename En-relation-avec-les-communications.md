# Où il est question de transmission d'informations

liens avec:
- entités (moyens de communication et communauté)

## Principe
- à chaque fois qu'une entité peut agir et qu'elle n'est pas occupée (cf. entités) elle peut communiquer avec les entités de sa communauté
<br/>[R1: est-ce qu'on envisage un créneau pour la communication (ex: avant action) ou deux (avant et après) ? Quel(s) impact(s) ?]
- les informations véhiculées dépendent du canal de communication, de la communauté et des entités concernées

## Types de communication
- informative : fonction de la perception d'une entité (ex: une entité non leader de l'équipe indique qu'elle voit un mob, un objet particulier, ...) ou de son état (blessée, ...)
- commandes : une entité demande à une autre de réaliser une ou plusieurs actions (ex: le leader de l'équipe mais on peut imaginer ça avec d'autres mobs)
- question : un message peut demander une prise de décision du leader d'une équipe
<br/>[R1: on envisage ce type de message ou on est dans le cas "informatif" avec une action spécial inséré dans le système de commandes de l'entité pour la mettre en attente ? Ex: le marine découvre une nouvelle porte et demande s'il doit explorer. Imaginons qu'aucune règle préalablement définie ne puisse être appliquée, il pourrait suspendre son plan d'exécution, envoyer un message au leader pour lui demander ce qu'il doit faire par exemple (?)]

### Sous-type de communication informative
- un message "audio" (représenté par du texte ou un ou plusieurs symboles)
- un message abstrait (un morceau de carte d'un étage du vaisseau tel qu'il est perçu par une entité, ...)

## Cible(s) d'un message
- un message peut être adressé à une entité ciblée ou à partagé à l'ensemble de la communauté à laquelle appartient la source
- un message peut être intercepté par une entité ne faisant pas partie de la communauté de la source<br/>[R1: par un moyen à définir]

## Réception d'un message
- un message informatif peut être transformé en vue d'être affiché (ex: texte ou suite de 1..n symboles)
- un message informatif peut modifier des structures internes partagées par la communauté ou propres au récepteur
<br/>[R1: les messages ont ils un impact au moment où ils sont émis ou au moment ou la cible peut agir (son prochain tour d'action) ? Le plus simple étant sans doute l'impact immédiat]

## Perturbation d'une transmission
- un canal de transmission peut subir une détérioration due à une cause externe (pour les besoins d'une mission la structure métallique d'un vaisseau peut brouiller les ondes radio utilisées par l'équipe) (perturbation générale sur ce canal de transmission de la communauté)
- une entité peut avoir son moyen de communication détériorée (source et/ou cible) (perturbation ciblée)
- le niveau de détérioration contrôle la corruption du message
- le niveau de stress et/ou de santé mentale de la cible peut détériorer le contenu d'un message (impact cible)
- le niveau de stress et/ou de santé mentale de la source peut détériorer le contenu d'un message (impact communauté)
- la corruption d'une transmission peut affecter les messages informatifs et les messages de commandes
