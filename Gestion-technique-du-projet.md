# Arborescence

Le projet suit l'arborescence suivante : 

* Animations
* Audio
> * Music
> * SFX
* Materials
* Plugins (cible par défaut des plugins dans Unity)
* Prefabs
* Resources
* Textures
* Sandbox
* Scenes
> * Level
> * Checkpoints
> * Player
> * Management
> * GUI
> * Cameras
> * Lights
> * World
> > * Grid
> > * Props
> * ReloadPositons
> * (Scripts)
> * Other
* Scripts

# Définitions

## Manager

Les éléments fonctionnels sont présent dans le dossier "Management" de chaque scène, puis dans l'objet "GameManager". C'est dans cet objet que sont affiliés les scripts liés à la scène entière tel que le "Dont Destroy On Load", Audio Manager" ou encore le "Game Over Manager".

## Player
Mise en place de tous les scripts liés directement au joueur et à son gameplay (Mouvement, Barre de vie, Drag and Drop...)

## Grid
Contient les tiles du niveau. 

## Props
Contient les éléments de décors et les objets ayant une physique du niveau. 

## ReloadPositions
A pour enfants les éléments qui doivent revenir à leur place initiale lors de la mort du joueur pour éviter le Soft Lock.

## Prefabs 
Contient les éléments préfabriqués d'un GameObject (sprite, animations associées, sons associés...)

## GUI
Contient tous les éléments de L'UI.

## Other

On mettra des éléments tel que "Transition" qui permet de faire la transition entre deux scènes. 

## Script 

Contient la totalité des Scripts du jeu. Si des scripts sont spécifiques à un niveau, il faudra alors rajouter un nouveau "Script" dans ses enfants.

## Sandbox

Cet élément est à placer dans le gitignore. Il s'agit de tous les tests personnels en local.