# Arborescence

Le projet suit l'arborescence suivante : 

* Animations
* Audio
  * Music
  * SFX
* Features
* Others
* Plugins
* Prefabs
* Resources
* Scenes
  * Level_(numéro du niveau)_
    * Game Manager
    * Cameras
    * Player
    * Reload Positions
    * GUI
    * Triggers
    * Checkpoints
    * World
    * Others
    * Sandbox **<!> Local uniquement**
* Scripts

# Structure générale

## Animations

Contient toutes les animations du jeu

## Audio

### SFX

Contient les fichiers audio liés aux effets

### Music

Contient les fichiers audio des musiques du jeu. 

## Features

C'est ici que sont développé toutes les fonctionnalités et les modules du jeu qui sont à intégrer directement dans une scène. A chaque fois qu'une feature est développée, la scène concernée doit être copiée en tant qu'enfant de cet objet et porter un nom identique à la branche qui sera push sur le dépôt GIT. Il ne faut jamais travailler directement sur les niveaux sous peine de conflits impossible à résoudre lors du merge sur la branche principale de développement. 

## Plugins

C'est un dossier généré automatiquement par Unity à chaque installation d'un plugin. Il ne contient actuellement que le plugin de GitHub. 

## Prefabs

Dans ce dossier seront stockés tous les prefabs du jeu. Il ne doivent jamais être utilisés directement mais copiés dans la scène au besoin. Il s'agit d'un dossier contenant des ressources réutilisable. En principe, tout élément utilisé dans le jeu et ne faisant pas parti de la tilemap doit être un préfabriqué présent dans ce dossier.

## Resources

Fonctionne avec le même principe que Prefabs, mais il contient toutes les ressources qui ont étés téléchargés via Unity store. Si des Prefabs, des sprites ou d'autre éléments sont utilisés effectivement dans le jeu, il faut les déplacer des les dossiers correspondants. 

## Scenes

Contient tous les niveaux du jeu ainsi que le menu principal. 

## Scripts

Contient la totalité des scripts C# personnalisés du jeu. 

## Others

Le dossier est composé des éléments qui ne correspondent à aucun autre critères des autres dossier, tel que le logo du jeu. 

# Structure d'un niveau

## GameManager

C'est dans cet objet que sont rattachés les scripts communs à toutes les scènes, tel que le "Dont Destroy On Load", "Pause menu" ou encore le "Game Over Manager". C'est ici qu'il faudrait instancier tous les éléments essentiels à l'entièreté du niveau et à la gestion du jeu. 

### Dont Destroy On Load

Cet élément contient tout ce qui ne doit pas être détruit lors de la destruction d'une scène. Elle ne sera détruite que lors du retour au menu principal ou lors du changement de niveau.

## Player
Sur cet objet sont rattachés tous les scripts à instancier liés directement au joueur et à son gameplay tel que Mouvement,  Drag and Drop ou Player Health.

## Cameras
Contient toutes les caméras du jeu, et notamment la Main Camera. 

## Reload Positions
A pour enfants les éléments qui doivent revenir à leur position X et Y initiale lors de la mort du joueur pour éviter le Soft Lock.

## Prefabs 
Contient les éléments préfabriqués d'un GameObject (sprite, animations associées, sons associés...). Il s'agit d'une source, et les éléments de se dossier doivent être copiés lors de leur utilisation.

## GUI
Contient tous les éléments de L'UI, soit Canvas et Inventory. Ce dernier montre le score du joueur.

## Others

On mettra des éléments tel que "Transition" qui permet de faire la transition entre deux scènes ou tout autre éléments relatif à une scène qui sont trop particuliers pour être placés ailleurs. 

## Sandbox

Cet élément est à placer dans le gitignore. Il s'agit de tous les tests personnels en local.

