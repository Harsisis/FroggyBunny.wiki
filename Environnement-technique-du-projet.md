# Arborescence

Le projet suit l'arborescence suivante : 

* Animations
* Audio
  * Music
  * SFX
* Materials
* Plugins (cible par défaut des plugins dans Unity)
* Sprites
* Prefabs
* Resources
* Textures
* Sandbox
* Scenes
  * GameManager
  * Level1 (scene)
    * Checkpoints
    * ReloadPositons
    * Player
    * GUI
    * Cameras
    * Lights
    * World
      * Grid
      * Props
    * Other
  * Level2 (scene)
[...]
* Scripts

# Définitions

## GameManager

C'est dans cet objet que sont affiliés les scripts liés à la scène entière tel que le "Dont Destroy On Load", Audio Manager" ou encore le "Game Over Manager".

### Dont Destroy On Load

Cet élément contient tout ce qui ne doit pas être détruit lors de la destruction d'une scène. Elle ne sera détruite que lors du retour au menu principal.

## Player
Mise en place de tous les scripts liés directement au joueur et à son gameplay (Mouvement, Drag and Drop...)

## Grid
Contient les tiles du niveau. 

## Props
Contient les éléments de décors et les objets ayant une physique du niveau. 

## ReloadPositions
A pour enfants les éléments qui doivent revenir à leur place initiale lors de la mort du joueur pour éviter le Soft Lock.

## Prefabs 
Contient les éléments préfabriqués d'un GameObject (sprite, animations associées, sons associés...). Il s'agit d'une source, et les éléments de se dossier doivent être copiés lors de leur utilisation.

## Sprites
Suit la logique de Prefabs mais uniquement avec des sprites.

## GUI
Contient tous les éléments de L'UI.

## Other

On mettra des éléments tel que "Transition" qui permet de faire la transition entre deux scènes. 

## Script 

Contient la totalité des Scripts personnalisés du jeu.

## Sandbox

Cet élément est à placer dans le gitignore. Il s'agit de tous les tests personnels en local.

## Level

C'est ici que sont présentes les différentes scènes.


