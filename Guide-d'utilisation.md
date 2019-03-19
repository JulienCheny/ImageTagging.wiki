# Introduction
Une fois le [guide d'installation](https://github.com/JulienCheny/ImageTagging/wiki/Guide-d'installation) terminé, un conteneur docker est en fonctionnement avec yolo, les scripts du projet et les ressources nécessaires (images, annotations).

Vous pouvez maintenant exécuter les commandes d'utilisation suivante.

## Générer les paramètres d'apprentissage des réseaux de neurones

#### Fichier configuration
Ce fichier contient toutes les configurations nécessaires à la commande suivante (chemins, formats de fichiers, constantes).
- [configs.conf](https://github.com/JulienCheny/ImageTagging/blob/master/app/configs.conf)
#### Fichier whitelist
Ce fichier contient des noms d'objets. c'est un filtre permettant de sélectionner une population d'objets parmi les 80 proposés par COCO.

- [whitelist.csv](https://github.com/JulienCheny/ImageTagging/blob/master/app/whitelist.csv)

#### Exécuter
```
docker-compose exec pycoco python3 app/GenNetworksParams.py -c app/configs.conf
```

Cette commande va générer un dossier pour chaque réseau de neurones à apprendre.

## Apprendre un réseau

Il faut exécuter cette commande pour chaque réseau de neurones à apprendre, et laisser le système tourner pendant plusieurs heures, jours ou semaines.

Les paramètres pour chaque réseau se trouvent dans le dossier /srv/datas/[nom_objet].

#### Exécuter

Ici par exemple nous apprenons le réseau de l'objet "person".
```
docker-compose exec pycoco ./darknet/darknet detector train datas/person/person.data darknet/cfg/yolov3-tiny.cfg
```

## Détecter des objets (mode standard)

Il est possible de détecter des objets dans un image en utilisant Yolo de Darknet. Nous pouvons utiliser une configuration par défaut et des poids pré-entraînés.

Voici la commande utilisant le script Shell de Darknet pour détecter des objets dans une image :

```
docker-compose exec pycoco ./darknet detect [config_réseau] [poids_réseau] [chemin_image]
```

Voici un exemple permettant de tester le fonctionnement du détecteur d'objets :

```
docker-compose exec pycoco ./darknet detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg
```

## Détecter des objets avec les graphes de relations spatiales

