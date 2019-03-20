# Structures générales

## Graphe généré
Ce graphe correspond à la classe « Humain ».
D’après le graphe, un objet « humain » est souvent à côté d’un objet « vélo » ou d’un objet « bus
». En observant l’histogramme de l’arc, entre H et V, nous pouvons remarquer que l’objet « vélo
» à 72% de chance d’être en dessous de l’objet « humain ». Ce graphe sera utilisé pour générer
un réseau de neurones, mais aussi pour intervenir dans le choix du prochain objet sur lequel
observer le graphe.
![Structure du graphe généré](https://github.com/JulienCheny/ImageTagging/blob/wiki-datas/rapports/latexsrc-S9/images/E_fonctsys4graph.png?raw=true)

## Apprentissage
Dans ce schéma Figure 7, le système suit plusieurs étapes nécessaires à la génération du résultat.
Tout d’abord, un premier apprentissage du détecteur multi-objets, YOLO, est effectué sur la
totalité des objets de la base d’images. Le réseau de neurones et les poids associés à celui-ci
vont être enregistrés.
![Structure générale de la partie Apprentissage](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/rapports/latexsrc-S9/images/G_structgen1train.png)

## Utilisation
Dans ce schéma Figure 8, YOLO est utilisé en « mode détection » afin de détecter les objets dans
l’image. Au début, une première détection est effectuée par un réseau de neurones connaissant
tous les objets. De cette détection, résulte une liste d’objets, avec pour chacun d’eux une
probabilité de correspondance et la boîte dans laquelle ils se trouvent. Ensuite, le programme
Ranking choisit l’objet le plus probable parmi les probabilités de correspondance proposées par
YOLO.
![Structure générale de la partie Utilisation](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/rapports/latexsrc-S9/images/H_structgen2use.png)

# Documentation

[Dossier documentation](https://github.com/JulienCheny/ImageTagging/tree/master/app/Documentation)

# Diagrammes

## Apprentissage
![Diagramme de classe de l'apprentissage](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/DiagClasse_Apprentissage.png)

## Utilisation
![Diagramme de classe de l'utilisation](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/DiagClasse_Utilisation.png)

# Guides
- [Guide d'installation](https://github.com/JulienCheny/ImageTagging/wiki/Guide-d'installation)
- [Guide d'utilisation](https://github.com/JulienCheny/ImageTagging/wiki/Guide-d'utilisation)

# Tests

- [Cahier de tests](https://github.com/JulienCheny/ImageTagging/blob/wiki-datas/DocTests.pdf)

# Démonstrations

## Génération de graphe de relation spatiale

### Commande
![Terminal fonction generation graphe](https://github.com/JulienCheny/ImageTagging/blob/wiki-datas/images/GraphGenerator.png)

### Résultat
Enregistrement du graphe : [Graph.gml](https://github.com/JulienCheny/ImageTagging/blob/wiki-datas/graph_test.gml)

## Génération des paramètres d'apprentissage Yolo

### Commande
![Terminal fonction GenNetworksParams](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/ParamGeneratorCommand.png)

### Résultat
![Terminal resultat fonction GenNetworksParams](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/ParamGeneratorResult.png)

## Détection d'images

### Commande

![Terminal fonction de Detection Yolo](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/DetectionYolo.png)

### Résultat

La détection retourne l'image suivante :

![image de test prédite](https://raw.githubusercontent.com/JulienCheny/ImageTagging/wiki-datas/images/predictions.jpg)