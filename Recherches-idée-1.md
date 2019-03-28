# Travaux

- Analyser les papers, thèses, mémoires et articles ([Ressources](https://github.com/JulienCheny/ImageTagging/wiki/Ressources)) sur la détection d'objets et les relations spatiales.

- Recherche de [détecteurs d'objets](https://github.com/JulienCheny/ImageTagging/wiki/Outils-d%C3%A9tection-d'objets).

- Recherche de [bases d'apprentissages](https://github.com/JulienCheny/ImageTagging/wiki/Bases-d'apprentissages).

- Mise en oeuvre de [Detectron](https://github.com/JulienCheny/ImageTagging/wiki/Installer-Detectron). [issue 1](https://github.com/JulienCheny/ImageTagging/issues/1)

## Fonctionnement du système dans son ensemble 

![Systeme image tagging](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/Systeme-image-tagging.png)

Plusieurs étapes sont nécessaires afin de détecter des relations sur une image. L'image doit tout d’abord passer dans un détecteur d'objets s'inspirant d'une base d'apprentissage. Celui-ci retourne les différents objets de l'image. Les objets sont ensuite classés. Par des coefficients de distance préenregistrés, des relations sont déterminées entre les objets. Un moteur de traitement linguistique est utilisé pour indiquer les liaisons par des mots.

## Les choix de recadrage du projet

![Tableau recadrage projet](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/Tableau-recadrage-projet.png)

En Rouge, ce sont les tâches qui sont trop complexe pour être mis en place pendant le projet

En vert, ce sont les tâches qui seront exécutés en priorité. Les autres seront envisageable en perspective d’évolution.

## Planning prévisionnel