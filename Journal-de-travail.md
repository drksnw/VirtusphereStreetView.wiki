# Journal de travail

| Date | Heures | Travail accompli | Remarques/Objectifs atteints/Difficultés |
|:----:|:------:|:----------------:|------------------------------------------|
|19.10.16|12h30-13h30|Ecriture bibiliothèque client|Ecriture d'une bibliothèque Java afin d'améliorer la réutilisation de la partie __"intéressante"__ du projet. L'utilité de l'utilisation d'une bibliothèque est discutable, étant donné le peu de code nécessaire à la communication, mais, comme dit précédemment, l'utilisation de la Virtusphere dans un autre projet Android (ou Java) est désormais grandement simplifiée. Il suffit en effet juste d'inclure la bibliothèque dans un nouveau projet, et d'implémenter les méthodes nécessaires.|
|19.10.16|10h35-11h30|Suite application serveur|La partie TCP est désormais implémentée et fonctionnelle, en tout cas lors des tests avec netcat. Aucun problème particulier n'a survenu lors de l'implémentation de cette partie. Le serveur TCP est très simple et fonctionne avec des threads, afin d'éviter que les boucles infinies situées dans le serveur (Attente de nouvelle connexion) ne bloquent pas le thread principal qui récupère les mouvements de la souris. Il reste encore à déterminer la sensibilité de la Virtusphere, afin de savoir si l'utilisation avec les paramètres actuels est possible.|
|06.10.16|11h10-11h30|Ecriture JavaDoc pour la classe ScreenHelper|N/A|
|06.10.16|11h05-11h10|Mise à jour du journal de travail|N/A|
|06.10.16|10h15-11h05|Début écriture application serveur|L'application récupère le déplacement de la souris, et replace la souris au centre de l'écran. Implémentation d'un KeyPressEvent afin de pouvoir quitter l'application. La souris est déplacée à l'aide du Robot Java AWT (java.awt.Robot). Aucune difficulté notable n'a survenu lors du développement de cette partie.|
|06.10.16|10h00-10h15|Séance hebdomadaire|Présentation des divers documents écrits pendant la semaine. Définition d'un milestone: Application serveur fonctionnelle jeudi 20.10.16. Utilisation de GitHub plutôt que de la forge de l'école|
|06.10.16|08h30-10h00|Fin planification|N/A|
|05.10.16|17h15-17h30|Suite de l'écriture du document d'analyse|Ecriture d'une section sur le choix entre TCP et UDP|
|05.10.16|16h45-17h15|Réflexion et écriture du protocole de communication|Le protocole final est très simple. Il est juste composé d'une commande envoyée par le serveur qui donne les déplacements de la souris en x,y, ainsi que d'une commande "ping" envoyée par le client pour s'assurer que la connexion est toujours établie. Vu que le protocole choisi est TCP, nous n'avons pas besoin d'envoyer une confirmation de récéption du paquet, vu que ceci est automatiquement géré par TCP.|
|05.10.16|16h30-16h45|Modification planification|N/A|
|29.09.16|11h35-11h45|Mise à jour du journal de travail|N/A|
|29.09.16|10h30-11h35|Début de l'écriture du document d'analyse|Ecriture de la section sur le choix entre le Bluetooth et le Wi-Fi|
|29.09.16|10h00-10h30|Séance hebdomadaire|Les points principaux de cette discussion ont été: 1) Etre plus détaillé dans le journal de travail / 2) Plus détailler la planification / 3) Ecrire un document d'analyse afin de justifier les choix qui ont été pris pendant le projet|
|29.09.16|08h30-10h00|Recherche déplacement souris|La Virtusphere fonctionne comme une souris, il faut donc un programme qui récupère les mouvements effectués par celle-ci. Plusieures solutions: 1) Détecter la direction dans laquelle la souris est déplacée / 2) Faire un delta entre la position de départ et celle d'arrivée. La solution qui sera retenue est la n°2. Il reste cependant certaines difficultés à surmonter, telles que la souris ne se déplace plus lorsqu'elle atteint le bord de l'écran.|
|22.09.16|10h45-11h15|Planification|N/A|
|22.09.16|10h00-10h45|Séance début de projet|N/A|
|22.09.16|08h30-10h00|Documentation sur diverses parties du projet|N/A|