MultiPass For Freedom

Comme dans [Le Cinquième Élément](https://www.youtube.com/watch?v=Fk--CQZdhZ4)

Multi pass car le jeu utilise le multicast pour envoyer des datas à tous les joueurs

### Blender Game Engine 2.72, python 3.4 et twisted.


#### Envoi en Multicast par le serveur de jeu

Le serveur envoie en permanence l'adresse ip locale du serveur. Au lancement d'un jeu, dès que l'ip est reçue par ce jeu, l'envoi en TCP vers le serveur commence.

#### Envoi en TCP par les clients vers le serveur

Avec une socket TCP connectée simple à chaque frame.

#### Twisted pour python 3.x

Les sources de twisted comprennent la version python2 et python3. Voir le Readme.

#### Un thread dans le Blender Game Engine 2.7x, voir le fichier once.py
Avantage:
* Permet d'utiliser twisted

Inconvénients:
* Marche bien pour recevoir en multicast
* Un client TCP ne peut envoyer qu'à 10 fps. Une simple socket python assure l'envoi en TCP sur le serveur.
* Si le jeu est lancé avec ["P"] dans l'interface Blender (ou clic sur Start du panneau Embedded Player), le thread continue à tourner après avoir quitter le jeu avec Echap ! Il faut toujours lancer le jeu avec blenderplayer: clic sur Start de Standalone Player, ou en ligne de commande:

 blenderplayer votre_blend.blend  

#### Des scripts python dans Blender qui n'ont pas besoin d'être rechargés

Les scripts python doivent être créés / modifiés dans un éditeur externe (par exemple Geany) et n'ont pas besoin d'être rechargés dans Blender. Seuls 2 scripts sont chargés dans Blender en tant que module, et ces scripts ne doivent jamais être modifiés, à savoir main_once.py et main_always.py

#### Le plus difficile; gérer les transitoires et les événements dans le temps

Il faudrait une class qui crée une ligne de temps sur le serveur ....