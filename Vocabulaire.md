# Où il est question de définir le vocabulaire employé
- une partie [game] de SpaceBanner se déroule en une ou plusieurs manches [round]
<br/>[R1: round ?]
- une manche est l'enchaînement d'un ensemble de missions [mission] dans un vaisseau donné par une équipe [team] donnée qui se solde par un succès (et conduit à une nouvelle manche) ou un échec (et signifie la fin de la partie)
- l'historique [history] de jeu comprend les informations sur le déroulement des manches, de l'état de l'équipe actuelle, ...
<br/>[R1: la partie qui suit décrit le cas "résolution non simultanée des actions"
- une phase [phase] de jeu contient les actions [action] qui se déroulent dans une tranche de temps donnée
- une phase est découpée en tours [turn]
- le nombre de tours dans une phase est déterminé dynamiquement (cf. déroulé d'une phase)
- un tour est une durée insécable de temps
- une action peut consommer un ou plusieurs tours entre son déclenchement et son exécution
- une action peut s'exécuter sur plusieurs tours (voire plusieurs phases)

- une manche se déroule dans un vaisseau
<br/>[R1: rien n'empêche d'avoir une équipe séparée dans des niveaux disjoints (sans accès entre eux) dans un même "vaisseau"]
- un vaisseau est composé de niveau
