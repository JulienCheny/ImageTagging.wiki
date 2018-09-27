### Prérequis
- Carte graphique NVIDIA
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