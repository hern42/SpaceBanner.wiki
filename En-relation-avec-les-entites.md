# Où il est question de ce qui constitue une entité au sens large

Cette partie est en lien avec :
- [les marines](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-les-caractéristiques-des-Marines), une spécialisation de ce qui est décrit ici
- [les combats](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-les-combats), l'application des informations décrites à la résolution d'actions
- [les mobs](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-les-mobs), l'IA peut se servir des caractéristiques physiques 
- [la boucle principale](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-la-boucle-principale), pour les questions de rapidité
- [la perception](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-la-perception), pour les organes de perception
- [les communications](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-les-communications), pour l'échange d'informations

## De l'association inter-entités
- une entité **peut** faire partie d'une communauté
- la communauté des entités formant l'équipe contrôlée par le joueur ou la joueuse est appelée "équipe"

## De la composition physique d'une entité
- une entité dispose d'un ou plusieurs membres
- un membre peut être vital ou non vital
- si un membre vital est détruit l'entité est détruite
- une entité dispose de points de vie
- un membre dispose de points de vie
<br/>[R1: oui, va falloir parler de la gestion des points de vie et de leur utilisation :) ]
- un membre peut porter une ou plusieurs arme
- un membre peut porter une ou plusieurs pièces d'équipement
- un membre peut être associé à un organe de perception
- si un membre est détruit, l'organe de perception est détruit, les armes et les pièces d'équipement peuvent être détruits ou tomber à terre
- si un membre associé à un organe de perception subit des dommages, l'organe de perception peut être détérioré temporairement ou de manière permanente
<br/>[R1: mince, va falloir agréger les informations parce qu'on risque d'en oublier lors du passage au code ! ici avec : perception]
- un membre peut être considéré comme une arme (corps à corps, ...)
- un membre peut servir à la locomotion
- la destruction d'un membre servant à la locomotion limite les mouvements possibles
- un membre peut être associé à un moyen de communication (ex: humain "audio")
</br>[R1: 1 seul moyen par entité ?]
- en cas de dégât sur un membre portant un moyen de communication, ce moyen peut être détérioré ou détruit

## Caractéristiques minimales d'une entité
Note: valable pour toutes les entités
- HP + HPA (armure) 
- AC
- liste des membres avec attribut vital/non vital, organe de perception et ventilation des HP
- la rapidité (et/ou l'initiative)
- liste des moyens de perception (contiendra les organes de perception indissociables de l'entité (vision, ...) et les objets pouvant servir à la perception)
- capacité de déplacement(?)
- la liste des terrains praticables (ou impraticables)
- liste des moyens de communication (ou 1 seul)
- lien vers sa communauté d'appartenance (peut ne pas être renseigné)
- **attention**: une partie de ces caractéristiques est optionnelle
- **attention**: certains objets peuvent être considérés comme entités (cf. [actions différées](https://github.com/hern42/SpaceBanner/wiki/En-relation-avec-la-boucle-principale))
- état occupé ou non (permet de savoir si une entité est absorbée par la réalisation d'une action particulière (ex: action différée) 
<br/>[R1: à creuser. cf. communications]



## ALTERNATIVE: HP / Dommages
[R1: présenter le système de dommage de Phoenix Command / FirebirdHQ]

## Communauté
[R1: section à déplacer dans une page propre ?]
- une communauté regroupe une ou plusieurs entités
- une communauté peut avoir une entité vitale de type "existence" dont la destruction provoque en cascade la destruction de toutes les entités de la communauté
- une communauté peut avoir une entité vitale de type "communication" dont la destruction provoque la destruction du canal de communication et de toutes les structures partagées par la communauté (ex: tuer la Reine rend les ouvriers incapables de se synchroniser ou d'avoir un comportement cohérent)
- une communauté peut avoir des structures partagées stockant de l'information et accessibles par toutes les entités qui la composent (d'une conscience collective ou toutes les informations d'une entité sont accessibles par tous, à un simple canal audio pour les marines par exemple). [ça permet d'avoir une action générale sur le moyen de communication. L'exemple précédent de la Reine ou une communication hachée entre les entités de l'équipe des marines avec des passages sans radio durant n tours/phases]
- une communauté peut avoir un leader
<br/>[R1: ? spécifique à l'équipe ou valable pour d'autres communautés ?]
