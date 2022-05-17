L'idée du script est d'avoir un piège de feu qui puisse se désactiver avec l'interaction du second joueur à la souris.
Nous devions donc clairement indiquer au joueur 3 éléments : 
- Le piège est actif quand la flamme s'agite, et le feu est souvent synonyme de danger pour le joueur.
- L'interrupteur permettant de passer en éteignant la flamme se trouve sous la flamme elle-même, ce qui est intuitif pour le joueur qui doit réfléchir vite si il veut marquer le plus de point
- La pression de l'interrupteur détruit la flamme / l'éteint, ce qui permet d'indiquer au joueur que la voie est libre.

Le script en lui-même doit faire plusieurs choses, il y avait plusieurs façons de faire mais j'ai choisi un modèle qui capte le clic de la souris pour changer l'animation et l'image de la flamme.

Dans un premier temps, l'animation de flamme doit s'arrêter : dans le cas contraire l'image changerait la seconde d'après (la frame d'après plus précisément).
Ensuite, l'image de la flamme et de l'interrupteur doivent changer : la flamme s'en va et l'interrupteur devient blanc indiquant qu'il a correctement été cliqué et qu'il n'est plus utilisable.

Concrètement, le script prend en paramètres plusieurs choses : 

![image](https://user-images.githubusercontent.com/91914847/168862725-c6b627fc-acd6-4a7d-8ce2-4aa6a3e23fa8.png)

- Le nom du feu
- Le "spriteRenderer" qui contient les images à charger
- Le "sprite" (image) à afficher lors du changement d'état (feu éteint)

![image](https://user-images.githubusercontent.com/91914847/168863066-24b2511d-9e9d-4066-aebd-a33eb8d3f1b2.png)

On commence par charger le spriteRenderer et on fait le lien entre son composant et celui du script (attribution).

![image](https://user-images.githubusercontent.com/91914847/168863216-cd0f4320-f656-467b-8725-579d3b170b3c.png)

Si le clic gauche est enfoncé, si il touche un feu nommé de la même façon que le nom du feu auquel est attaché le script : il active la fonction ToggleLight.

![image](https://user-images.githubusercontent.com/91914847/168863621-acd1c6f2-1ed4-4211-beaf-5590c4c16c20.png)

Cette dernière détruit l'animator qui empêche le script de changer et met le feu à son statut éteint.



