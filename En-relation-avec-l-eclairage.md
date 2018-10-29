# Où il est question d'éclairage et de son impact sur la perception de l'environnement (et vice versa)

- les entités qui utilise la vision "humaine" ont besoin d'une source de lumière pour percevoir leur environnement
- comme un vaisseau peut être composé de plusieurs niveaux, il y peut y avoir un nombre important de sources lumineuses actives à chaque moment

## En relation avec
-  [Notebook eclairage](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/wiki/lighting.ipynb)

## Différents types d'éclairage
- point d'origine + cone de diffusion (spotlight) : lampe torche, lumières spéciales (ex: spots le long d'une coursive); ce sont des sources dynamiques (elles peuvent se déplacer)
- surface (?) : éclairage d'une pièce par le plafond (autre cas?) ; ce sont des sources statiques

## Corps bloquants les rayons lumineux
- les rayons lumineux sont bloqués par un élément de structure (cloisons et porte) sauf indication spéciale (transparence)
- les rayons lumineux d'un éclairage de type "plafonnier" ne sont bloqués que par un élément de structure (cloison et porte)
- Est-ce qu'un mob ou une entité peut bloquer une source lumineuse ? ex: `@..1..2` .@ le leader pointe sa lampe vers la droite et 1 et 2 sont deux mobs. Sans autre source lumineuse, 2 est il visible ? La réponse est elle fonction d'une caractéristique de 1 (taille, poids,  ...) ? [cf. TECH: Mise à jour de l'éclairage]

## TECH: Mise à jour de l'éclairage, mob et structure
Deux éléments ont un impact majeur sur la gestion de l'éclairage des scènes :
- si un mob peut bloquer les rayons lumineux,
- si des éléments de structure, en dehors de l'ouverture / fermeture de portes, peuvent être détruits (ou ajoutés) dynamiquement [à mettre en lien avec la partie structure d'un vaisseau](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-la-carte-des-niveaux)

La réponse à la première question a un impact massif sur tout le système d'éclairage. Si un mob peut bloquer la lumière d'une source, l'éclairage doit potentiellement être recalculé après chaque action d'une entité qui se trouve dans la zone d'influence d'une source lumineuse.
Ca veut dire a) trouver ces entités (spacial hashing, quadtree, ou simplement une liste triée des plus proches voisins, ...) b) calculer les impacts sur l'éclairage avant de déterminer ce que perçoit la prochaine entité dont c'est le tour d'agir.




