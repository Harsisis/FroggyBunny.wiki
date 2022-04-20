# 🐝 Abeille et Projectile 🐝 

Premièrement, je vais vous expliquer comment mettre en place une abeille et son projectile accompagné par son script Shot.
Puis deuxièmement, comment mettre en place l'animation de l'abeille puis celle du projectile.
Troisièmement, comment synchroniser les deux animations.

## Mise en place d'une abeille accompagné par son projectile

### Voici les étapes à réaliser pour mettre en place les Gameobject dans Scene.

* Se déplacer dans l'onglet Project de Unity.

  ![1 1](https://user-images.githubusercontent.com/91696201/164198460-e14b7fcf-3d38-4499-b930-cf2dfeb25b8f.PNG)

* Repérer dans l'onglet Project de Unity le premier GameObject de l'attaque de Bee et l'image Bullet.

  Ces deux GameObject se trouvent dans "Assets/Pixel Adventure 2/Assets/Ennemies/Bee".
  
  ![1 2](https://user-images.githubusercontent.com/91696201/164198946-fdd98be3-930e-4f1e-bca7-f781dea92066.PNG)

* Déployer le groupe "Attack (36x34)" puis glisser déposer le premier GameObject dans Scene.
  
  ![1 4](https://user-images.githubusercontent.com/91696201/164200532-fda62e09-0111-400b-8856-26d7cbc0d059.PNG)

* De même pour le groupe "Bullet".

  ![1 5](https://user-images.githubusercontent.com/91696201/164200815-c8f1c58a-800c-4f97-90c3-4d136c165dc1.PNG)

### Voici comment grouper le GameObject Bee (Abeille) et Bullet (Projectile).

* Se déplacer dans l'onglet Hierarchy de Unity.
  
  ![2 0](https://user-images.githubusercontent.com/91696201/164202098-3e077fbe-faef-41f6-9c70-64b9d5234fb6.PNG)

  ![1](https://user-images.githubusercontent.com/91696201/164196953-6b5abf62-3ddf-4b16-9290-7c80a76aeba7.PNG)

* Group Bee(s) sert à grouper le ou les GameObject Bee et Projectile(s).

* Bee (Abeille) est l'abeille.

* Projectile(s) permet de grouper le ou les Bullets (Projectiles).

* Bullet (Projectile) est le projectile.

### Modification de Bee.

* Dans l'onglet Animation, il faut créer une Animation.

  ![3 1](https://user-images.githubusercontent.com/91696201/164206273-7791ca62-06b1-43a4-8adf-bd571d8d123a.PNG)

* Se déplacer dans l'onglet Project de Unity.

  ![1 1](https://user-images.githubusercontent.com/91696201/164198460-e14b7fcf-3d38-4499-b930-cf2dfeb25b8f.PNG)

* Glisser déposer les Assets de Attack (36x34) dans l'onglet Animation, puis les placer entre 0 et 0.50.
  
  Ajoutez une deuxième fois le premier Asset de Attack (36x34) à 1.50.

  ![3 2](https://user-images.githubusercontent.com/91696201/164208865-e5ff01bd-1890-424b-8e98-2e9b08eb898f.PNG)
  
* Puis tester l'animation en cliquant sur le bouton Play.

  ![3 3](https://user-images.githubusercontent.com/91696201/164211436-9bd8bba9-718f-48b6-bb49-30766aec1de4.PNG)