# Présentation fonctionnalités 

## Concept de la fonctionnalité

Certains obstacles du jeu ont été créés pour être interactif.
Le but est de les passer, donc on doit pouvoir les casser.

## Comment casser le rocher

Comme le jeu a été pensé pour 2 joueurs, le joueur à la souris doit cliquer sur le rocher pour le faire disparaitre et permettre à Froggy de passer.

Chaque clic casse un peu le caillou (en réalité, l'image change pour arriver sur une image plus en morceaux que la précedente) jusqu'à le faire disparaitre complètement.

## Explications du script 

Le script contient un gestionnaire d'"assets", qui va charger les "sprites" (images) une à une à chaque fois qu'on clique sur le rocher.
Il faut donc présélectionner les images à charger lors du clic et la taille du tableau d'images.
A la fin du tableau, le script détruit le game object ce qui permet au joueur de passer.
Il a été question de gestion de tag "BreakableRock" pour éviter de détruire le caillou en cliquant dans le vide, ou sur un autre object.