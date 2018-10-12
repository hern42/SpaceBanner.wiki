# Où il est question de se dégommer du mob (et vice versa)
liens avec:
- perception
- entités (marines, mob, ...)

- une entité peut disposer d'une ou plusieurs armes
- une arme peut être un objet
- une arme peut être un ou plusieurs membres d'une entité
- une arme est portée par un ou plusieurs membres (cf. slots)
- une entité peut définir une arme par defaut

## Chronologie d'une passe de combat
### Sélections
- choix de l'arme
  - par défaut l'arme par défaut
  - sinon choix de l'arme
- choix de la cible [dépend de l'arme]
  - par défaut la dernière visée ou la plus proche
  - sinon mode de sélection d'une cible (ou d'une zone) via une IHM
- validation de la sélection (portée, etc.) [R1: visibilité sans prise en compte éclairage ?]

### Récolte des informations
- distance source - cible
- éclairage / couverture cible

### Boucle de résolution
Note: boucle potentielle tir / dégâts si tirs multiples (rafale) ou sous-projectiles (fragmentation, ...)

#### Résolution du tir (entité source)
- dégâts, type de dégâts et localisation (membre(s)) en fonction de : 
  - caractéristiques de l'entité qui agit (compétence?, niveau de stress, bonus si temps passé à viser, ...)
  - caractéristiques de l'arme
  - distance
  - éclairage / couverture

#### Résolution des dégâts (entité cible)
- modification des caractéristiques de la cible en fonction de :
    - dégâts, type de dégâts et localisation (fournis par la résolution du tir)
    - caractéristiques de la cibles (AC, ...)

Note: activation potentielle des déclencheurs sur la cible

## Combat vu par le leader

