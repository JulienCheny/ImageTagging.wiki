# Introduction
Une fois le [guide d'installation](https://github.com/JulienCheny/ImageTagging/wiki/Guide-d'installation) terminé, un conteneur docker est en fonctionnement avec yolo, les scripts du projet et les ressources nécessaires (images, annotations).

Vous pouvez maintenant exécuter les commandes d'utilisation suivante.

# Commandes

## Générer les paramètres d'apprentissage des réseaux de neurones

#### Fichier configuration
Ce fichier contient toutes les configurations nécessaires à la commande suivante (chemins, formats de fichiers, constantes).
#### Fichier whitelist
Ce fichier contient des nom d'objets. c'est un filtre permettant de sélectionner une population d'objets parmi les 80 proposés par COCO.

#### Exécuter
```
docker-compose exec pycoco python3 app/GenNetworksParams.py -c app/configs.conf
```