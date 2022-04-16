# Composition musicale ♪  

La fonctionnalité du Drag'n Drop est un élément de gameplay multijoueur qui permet la coopération entre les deux joueurs.

## Prérequis ⚠️ 
### Téléchargement du paquet 
Sur Unity, aller dans l'onglet "Component" puis "Paquet Manager" et enfin "Packages"
Une fois sur cette page vérifiez en haut à gauche que que l'on recherche dans unity registry puis rechercher "input system", installer ce paquet.

Il faut également installer "Custom binding composite" dans les samples afin de pouvoir créer des écoutes sur les inputs.

Une fois l'installation terminé pensez à redémarrer Unity.

### Installation du packet et conflit
Une fois unity lancé, vous allez faire face à un conflit entre les systèmes de gestion d'input.
Pour résoudre ce conflit :
1. Onglet "Edit"
2. Onglet "project settings"
3. Onglet "Player"
4. Paramètre "active input handling"
5. Sélectionner "Both"

![player_setting](https://user-images.githubusercontent.com/44612207/161734721-4860096f-317c-4c58-b84b-68f3cc6d3c74.png)


## Fonctionnement 🧑‍💼 
### Tag : Draggable
Il est important que le GameObject auquel vous souhaiter donner ce Tag, si il n'existe pas sur votre projet penser à le créer : "Draggable"

### Script : DragAndDrop 📄 
Ajouter le script sur le GameObject

![image](https://user-images.githubusercontent.com/56965488/161718543-7d3cce2a-47cd-4625-b19e-2efb43322340.png)

Ce script possède plusieurs champs à renseigner :

* input : champ à remplir avec la bonne input, voir section input
* Mouse Drag Physic Speed : règle la vitesse avec laquelle le mur va suivre le pointer, marche uniquement avec un rigidBody2D
* Mouse Drag Speed : règle la vitesse avec laquelle le mur va suivre le pointer, marche uniquement avec un rigidBody simple
* Xaxis : Boolean qui une fois coché permet à l'objet de se déplacer sur l'axe X
* Yaxis : Boolean qui une fois coché permet à l'objet de se déplacer sur l'axe Y

### Input (exemple clic gauche souris) 🐁 
1. Ajouter une input

![image](https://user-images.githubusercontent.com/56965488/161719497-3097f458-9123-4e67-8e3f-ed93cf7acefa.png)

2. Sélectionner "Add Binding"

![Capture d’écran (15)_LI](https://user-images.githubusercontent.com/56965488/161720210-a5512be1-7dfc-4e1a-8f20-2dc7e800391b.jpg)

3. Choisir le Path d'input en "Mouse"

![Capture d’écran (16)](https://user-images.githubusercontent.com/56965488/161720479-4a990bfc-d595-463d-b0cd-5182b759f0c1.png)

4. Choisir le type d'input "Mouse" en "Left Button"

![Capture d’écran (17)](https://user-images.githubusercontent.com/56965488/161720846-bc7bdfca-5e5b-40d3-a5b0-99b5d3aec048.png)

### Unity Component 🗳️ 
Un boxCollider2D ainsi qu'un rigidBody sont nécessaire pour faire marcher le script
* Si vous voulez utiliser la gravité, alors appliquer un rigidBody2D et utiliser le champs "Mouse Drag Physic Speed"
* Sinon si vous ne voulez pas utiliser la gravité, alors appliquer un rigidBody et utiliser le champs "Mouse Drag Speed"