# Où il est (encore) question de vision et d'éclairage

L'objectif de cette partie est de comparer différentes techniques liées à la modélisation de la vision et/ou de l'eclairage. Les notebooks permettent d'approcher le rendu visuel cible.

<br/> Les notebooks sont placés dans la **branche "notebooks"** du projet SpaceBanner. 

## Les notebooks Python

- utilisez les liens marqués "(styles)" pour garantir l'affichage des tableaux en couleur et un rendu de la visualisation. Les liens pointent sur nbviewer.jupyter.org pour l'interprétation des pages (styles appliqués aux tableaux pandas). 
- les liens git sont là pour permettre un accès à la page de code réelle du projet et permettre des modifications.

### La base

L'idée de départ pour les questions de visualisations dans SpaceBanner : déterminer l'angle du secteur angulaire qui traverse une cellule. En comparant la valeur du secteur angulaire en situation (avec les obstacles) au secteur angulaire maximal théorique (sans obstacle) on peut connaitre l'impact d'éventuel obstacles et le degré de dissimulation de la cellule aux yeux d'une entitée. 

Ce ratio peut aussi servir pour un calcul d'éclairage quand la source lumineuse considérée est portée par l'entité. Ces notebooks permettent de détailler la méthode et d'avoir un aperçu du rendu en utilisant un nombre limité de niveaux de gris ou la gamme complète disponible avec les couleurs RGB 8bits.

#### Avec rendu

* [Notebook vision (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting.ipynb)
* [Notebook eclairage - les murs (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_walls.ipynb)
* [Notebook eclairage - atténuation à partir du ratio de couverture des secteurs (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_falloff.ipynb)


#### Liens internes git SpaceBanner

* [Notebook vision (git)](https://github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting.ipynb)
* [Notebook eclairage - les murs (git)](https://github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_walls.ipynb)
* [Notebook eclairage - atténuation à partir du ratio de couverture des secteurs (git)](https://github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_falloff.ipynb)

### ... Peut on aller plus loin ?

La question se pose de savoir si on peut opter pour une autre technique d'illumination de scène en fonction des éclairages.

### Radiosité

Et pourquoi pas en utilisant la radiosité ? La base en deux mots :

- **indépendante** de l'observateur
- on connait les sources lumineuses, on considère les surfaces comme des diffuseurs parfaits [à nuancer] et on se retrouve avec un joli système d'équations à résoudre pour déterminer la radiance de chaque surface de la scène
- résolution itérative
- en général le système suit la cinématique : 
    - subdivision des surfaces initiales en patchs, 
    - pour un patch cible on cherche à savoir la quantité de lumière qu'il reçoit des autres surfaces de la scène (ou l'inverse : dans quelle mesure un patch source contribue à la lumière perçue par tous les patchs cibles)
    - pour ça on a besoin d'établir ce que la cible perçoit de la source (le facteur de forme)
    - on itère pour résoudre le système d'équations de la scène jusqu'à stabilité

Quelques remarques:

- parfait pour les sources statiques (éclairage d'une pièce par exemple) mais à voir ce qu'on peut récupérer pour tout ce qui est dynamique
- la configuration de l'environnement permet de subdiviser les scènes et réduire de manière importante le nombre de patchs nécessaires aux calculs (quadtree / octree)
- nécessaire de simuler un environnement 3D pour intégrer les plafonniers et faire les calculs avant de repasser en 2d [R1: qui a parlé d'over engineering ? :/]
- des techniques pour gérer les changements d'intensité d'une source lumineuse, ou simuler une lampe allumée / éteinte (émission d'énergie négative, ...)
- des techniques pour simuler des phénomènes volumiques (brouillard, absorption lumineuse, paroi transparente, ...)

Ci dessous le "making of" d'un prototype pour voir où ça peut nous mener...

#### Avec rendu

* [Notebook radiosité - tests détermination facteur de forme rectangle vs rectangle (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_rad_formfactor_rect.ipynb)
* [Notebook radiosité - scène de test facteurs de forme (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_rad_formfactor.ipynb)
* [Notebook radiosité - scène radiosité (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_radiosity.ipynb)
* [Notebook radiosité - scène de test facteurs de forme et occlusion (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_radiosity_occlusion.ipynb)
* [Notebook radiosité - scène, radiosité sur sources dynamiques (styles)](https://nbviewer.jupyter.org/urls/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_radiosity_dynamic1.ipynb)


#### Liens internes git SpaceBanner

* [Notebook radiosité - tests détermination facteur de forme rectangle vs rectangle (git)](https/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_rad_formfactor_rect.ipynb)
* [Notebook radiosité - scène de test facteurs de forme (git)](https:/github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_rad_formfactor.ipynb)
* [Notebook radiosité - scène radiosité (git)](https://github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_radiosity.ipynb)
* [Notebook radiosité - scène de test facteurs de forme et occlusion (git)](https://github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_radiosity_occlusion.ipynb)
* [Notebook radiosité - scène, radiosité sur sources dynamiques (styles)](https://github.com/hern42/SpaceBanner/blob/notebooks/Notebooks/lighting_radiosity_dynamic1.ipynb)

#### Et Maintenant ?

Ce qu'on a :

- une technique pour calculer les facteurs de forme de manière relativement performante quand des obstacles sont présents
- le moyen de calculer l'exitance de chaque surface d'une scène en fonction des sources lumineuses présentes
- le moyen de convertir cette exitance en couleur RGB via un _tone mapping operator_

Pour boucler ce POC il reste les points suivants à aborder :

- OK (majeur) savoir si cette technique peut être utilisée pour toutes les sources lumineuses de SB. En particulier celles dont :
    - la position est dynamique (portée par une entité). **note R1:** si on fait l'approximation de remplacer la lampe portée par une entité par la cellule du plafond située au dessus de celle-ci la solution existe déjà !
    - l'émisison de lumière ne suit pas la loi de Lambert et dont modèle de diffusion est non parfait (spot light). **note R1:** comment limiter les recalculs au maximum ; peut on facilement mettre à zéro les facteurs de formes qui ne sont pas dans la zone de diffusion de la source ; ...
- (majeur) les portes
- (majeur) le découpage en "zones" isolées pour le calcul des facteurs de forme (et ne pas se retrouver à devoir gérer un niveau complet qui rendrait à nouveau la solution inutilisable)
- (mineur+) les effets volumiques (brouillard, etc.)
- (mineur) tester la communication Python / C
- (mineur) tester Cython
- (majeur-) écrire les fonctions de passage 2d des niveaux vers les 3d et vice versa **note R1:** avec la prise ne compte des murs de plus d'1 bloc, des blocs isolés, etc.
