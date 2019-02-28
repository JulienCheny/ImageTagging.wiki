- installe linux mint (19.1)

- connecte wifi + (set dns) :

````
echo "nameserver 8.8.8.8" > /etc/resolv.conf
````

- installer drivers graphique

- mise à jour des paquets et repositories :

````
apt-get update
apt-get upgrade
````

- installer les paquets nécessaires à l'installation :

````
apt-get install build-essential cmake git
````

- installer cuda (10.1) ubuntu :
      https://developer.nvidia.com/cuda-downloads

- (optionnel ?) installer opencv :
      http://carlosdeoliveira.net/en/general/install-opencv-3-3-0-for-linux-mint-18-2ubuntu-for-deep-learning/

- installer docker :
      https://agipme.fr/2018/10/installation-de-docker-sur-linux-mint-19.html

- installer nvidiadocker :
      https://medium.com/@sh.tsang/docker-tutorial-5-nvidia-docker-2-0-installation-in-ubuntu-18-04-cb80f17cac65
      https://github.com/NVIDIA/nvidia-docker/issues/848

- installer darknet :
      https://pjreddie.com/darknet/install/
      (remarque : GPU=1 et 'export PATH=/usr/local/cuda-10.1/bin${PATH:+:${PATH}}' avant de make : https://github.com/pjreddie/darknet/issues/200)

- redemarrer (attention les path sont oubliés mais n'empeche pas l'execution)

- après le make de darknet et test simple en GPU=1 (./darknet detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg)

- deplacer darknet.py à la racine
````
mv python/darknet.py .
````

- modifier les paths dans darknet.py
````
///// old line 48
///// lib = CDLL("libdarknet.so", RTLD_GLOBAL)
lib = CDLL("/home/prd/Documents/darknet/libdarknet.so", RTLD_GLOBAL)

[...]

///// old line 151
net = load_net("cfg/yolov3-tiny.cfg", "yolov3-tiny.weights", 0)

````