## Prérequis Matériel
- Une Carte graphique NVIDIA supportant CUDA : ([liste de ces cartes](https://www.geforce.com/hardware/technology/cuda/supported-gpus))

## Prérequis logiciel
- Un système d'exploitation Linux (version actuelle : [Linux Mint](https://linuxmint.com/download.php) 19.1 tessa)
- [Le driver nvidia](https://www.nvidia.fr/Download/index.aspx) (version actuelle : 418.39)
- [Cuda](https://developer.nvidia.com/cuda-downloads) (version actuelle : 10.1)
- [Docker](https://docs.docker.com/install/)
- [Docker-compose](https://github.com/docker/compose/releases)
- [Nividia-docker-v2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)) (voir [issue](https://github.com/NVIDIA/nvidia-docker/issues/848) pour l'installation linux mint)

#### Alternative d'installation du driver Nvidia

Exécuter la commande suivante : 

```
sudo ubuntu-drivers autoinstall
```

## Installer le projet

### Packages nécessaires aux installations suivante et à l'utilisation du projet

```
sudo apt-get install build-essential cmake git apt-transport-https ca-certificates curl software-properties-common
```