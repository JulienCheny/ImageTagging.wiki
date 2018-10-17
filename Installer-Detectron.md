## Installation Docker

### Prérequis
- Carte graphique NVIDIA
- Drivers NVIDIA, CUDA et peut être CUDNN
- Docker

### Installer Docker

- [Pour Windows 7](https://docs.docker.com/toolbox/overview/)
- [Pour Windows 10](https://docs.docker.com/docker-for-windows/install/)
- [Pour linux debian](https://docs.docker.com/v17.12/install/linux/docker-ce/debian/)

### Installer Detectron

- Récupérer le [Dockerfile](https://raw.githubusercontent.com/facebookresearch/Detectron/master/docker/Dockerfile) de Detectron ("Enregistrer sous" pour windows et "wget" pour linux).
- Construire l'image et lancer le conteneur.

```
$ docker build -t detectron .
$ docker run --rm -it detectron
```

## Installation avec Anaconda

https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10#1-install-tensorflow-gpu-15-skip-this-step-if-tensorflow-gpu-15-is-already-installed

### Prérequis

- Carte graphique NVIDIA
- Drivers NVIDIA, CUDA et CUDNN
- Python 3.5 (3.7 trop récent)
- Anaconda

### Installation tensorflow

https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md

- exécuter dans l'invite de commande cmd :
```
# Pour GPU
$ pip install tensorflow-gpu
``` 