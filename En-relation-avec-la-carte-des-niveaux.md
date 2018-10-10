# Discussion en relation avec la création du vaisseau à explorer...

## À quoi doit ressembler un niveau
- Un vaisseau n'est pas un dungeon !
- doit être généré aléatoirement
- pas de niveau "pièces carrées séparées par des couloirs" comme dans le boardgame... (on vaut mieux que ça !)
- escalier/ascenseurs persistant (i.e. positions en x,y identiques sur tous les niveaux pas comme dans *crawl*)

## La question des conduits (qui ne peuvent être empruntés que par les mobs stealers)

## Mobilier
- portes
- ascenseurs
- escaliers
- terminaux "informatiques"
- armoires ?

## Niveaux "fixes" (i.e. morceaux de niveau codés en dur et appelables à loisir)
- hangar
- salle des machines

---

ADG : comment gérer les générateurs de mob ? mobilier ? on peut penser à la grande salle aux oeufs dans *Aliens*...
R1 [-> ADG] : mobilier ou comme une créature qui ne peut pas se déplacer. A savoir si on veut permettre au joeur de détruire le générateur. On pourrait faire une distinction mobilier / entité (pour être plus général que "créature") avec comme distinction qu'une entité peut agir (donc est prise en compte au moment de la détermination de l'initiative) alors que le mobilier non. Ca permet au générateur de ne pas être un cas spécial. Quand c'est son tour d'agir, on vérifie si les conditions de l'action sont remplies (espace disponible, etc.) et si c'est le cas, il génère un mob.
