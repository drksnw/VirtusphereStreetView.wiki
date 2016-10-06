# Projet P3 - Documentation des choix

Ce document sert à garder une trace des choix effectués lors de la conception du projet, ainsi que d'une explication concernant chaque choix.

## 1. Partie communication

Cette partie décrit les choix principaux concernant la communication entre le PC étant connecté à la _Virtusphere_ et le téléphone.

### 1.1 Technologies disponibles

Afin de communiquer entre le PC et le téléphone, deux technologies me sont venues à l'esprit:

* Bluetooth
* TCP/IP via Wi-Fi

### 1.2 Bluetooth

Le bluetooth est la première technologie qui m'est venue à l'esprit, tout simplement car tout les téléphones sont dotés de Bluetooth.

#### Avantages

* Compatible avec tous les téléphones
* Relativement simple d'utilisation

#### Inconvénients

* Phase de connexion plus laborieuse
* Bluetooth pas forcément constamment enclenché sur tous les téléphones (Gourmand en batterie)
* Nécessite une antenne Bluetooth sur le PC

### 1.3 Wi-Fi

La seconde technologie utilisable dans mon cas, est une simple connexion TCP/IP via Wi-Fi.

#### Avantages

* Simple d'utilisation
* PC forcément connecté au réseau

#### Inconvénients

* Nécessite que le téléphone et le PC soient sur le même réseau

### 1.4 Bluetooth ou Wi-Fi ?

Pour ce projet, la technologie utilisée sera le Wi-Fi.

#### Justification

Très peu de PC sont dotés nativement d'une antenne Bluetooth, tandis qu'il sera forcément connecté à un réseau.

De plus, la connexion entre le téléphone et le PC peut être automatisée, p. ex. via un certain paquet envoyé sur le broadcast, ce qui éliminerait l'étape où l'utilisateur doit entrer l'adresse IP (Complexe avec le cardboard).

### 1.5 TCP ou UDP ?

Maintenant que le choix s'est porté sur le Wi-Fi, il reste à choisir entre une connexion TCP ou une connexion UDP

#### Le choix

J'ai choisi d'utiliser TCP, car la confirmation de l'arrivée des paquets est automatiquement gérée. En effet, il est important que tous les paquets envoyés arrivent bien au destinataire, sinon l'utilisateur se déplace dans la boule, mais il ne voit pas ce résultat, ce qui peut provoquer des nausées.
