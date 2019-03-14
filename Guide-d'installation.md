## Prérequis Matériel
- Une Carte graphique NVIDIA supportant CUDA : ([liste de ces cartes](https://www.geforce.com/hardware/technology/cuda/supported-gpus))

## Prérequis logiciel
- Un système d'exploitation Linux (version actuelle : [Linux Mint](https://linuxmint.com/download.php) 19.1 tessa)
- [Le driver nvidia](https://www.nvidia.fr/Download/index.aspx) (version actuelle : 418.39)
- [Cuda](https://developer.nvidia.com/cuda-downloads) (version actuelle : 10.1)
- [Docker](https://docs.docker.com/install/)
- [Docker-compose](https://github.com/docker/compose/releases)
- [Nividia-docker-v2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)) (voir [issue](https://github.com/NVIDIA/nvidia-docker/issues/848) pour l'installation linux mint)

## Caryall automatique de toutes les installations de ce guide

[Installation auto caryall](https://github.com/JulienCheny/ImageTagging/wiki/Installation-auto-caryall)

## Installer le projet

### Package(s) nécessaire(s) aux installations suivante et à l'utilisation du projet

```
sudo apt-get install git wget unzip
```

### Récupérer le projet

```
git clone https://github.com/JulienCheny/ImageTagging
```

### Installer l'environnement docker du projet

Cette étape télécharge des images docker volumineuses.

```
cd ImageTagging
docker-compose up -d
```

### Télécharger les images du projet

Cette étape télécharge 38Go d'images coco. 
Il est possible d'utiliser seulement la version 2014 ou 2017 afin de diviser par deux le temps de téléchargement. Il faudra ensuite modifier les variables dans le fichier de configuration (configs.conf) valFiles et trainFiles.
```
./download-cocoimages.sh
```