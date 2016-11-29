MultiPass For Freedom

Comme dans [Le Cinquième Élément](https://www.youtube.com/watch?v=Fk--CQZdhZ4)

Multi pass car le jeu utilise le multicast pour envoyer des datas à tous les joueurs

#### Envoi en TCP par les clients vers le serveur
Avec une socket TCP connectée simple à chaque frame

#### Envoi en Multicast par le serveur de jeu

#### Twisted pour python 3.x

#### Un thread dans le Blender Game Engine 2.7x, voir le fichier once.py
Avantage:
* Permet d'utiliser twisted

Inconvénients:
* Marche bien pour recevoir en multicast
* Un client TCP ne peut envoyer qu'à 10 fps

#### Des scripts python dans Blender qui n'ont pas besoin d'être rechargés

#### Le plus difficile; gérer les transitoires
Il faudrait une class qui crée une ligne de temps sur le serveur