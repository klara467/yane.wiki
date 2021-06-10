Nous allons maintenant voir deux exemples importants si l’on veut comprendre le fonctionnement de yane et Docker. 

 ## 1 - Exemple d’un réseau Docker :

***


Cet exemple explique comment Docker peut permettre la mise en place d'un réseau. Ici seulement Docker est utilisé (pas de yane ;-)). Cependant il peut vous permettre de comprendre comment yane intègre Docker quand bien même il ne le réalise pas exactement de la même façon. Le but de cet exemple est de vous familiariser avec Docker et de mettre en pratique ce que nous avons vu précédemment. Le même exemple réalisé avec yane se trouve [ici](https://github.com/SylvainDaste/yane/tree/908937b3e405379cf55557eb002b8f3bf9692d9c/examples/docker-1).

**Script :** à la fin de cet exemple vous trouverez un script récapitulant les différentes commandes vu ici.

**Attention :** N’oubliez pas de stopper et d'enlever vos conteneurs lorsque vous n'en n'aurez plus besoin : `$ docker kill <ID_CONTENEUR>` et `$ docker rm <ID_CONTENEUR>` / `$ docker system prune` pour tout supprimer

### Détails de la configuration souhaitée : 

***

![](https://github.com/klara467/yane/blob/master/wiki_img/reseau_simple_1.jpg)
Sous réseau br0 : 192.168.1.0/24
| Stations | A | B | C |
| -------- | - | - | - |
| Adresses IP | 192.168.1.10 | 192.168.1.20 | 192.168.1.30 | 


Sous réseau br1 : 192.168.2.0/24

| Stations | C | D | E |
| -------- | - | - | - |
| Adresses IP | 192.168.2.10 | 192.168.2.20 | 192.168.2.30 | 

### Création des ponts : 


***

```
$ docker network create -d bridge --subnet 192.168.1.0/24 br0
$ docker network create -d bridge --subnet 192.168.2.0/24 br1
``` 

Ces deux commandes vont mettre en place deux ponts que l'on peut observer avec `$ brctl` ou `$ docker network ls` :  
```
root@ubuntu:~/Documents$ brctl show
bridge name             bridge id               STP enabled     interfaces
br-48ed238142f0         8000.02426b4a0c5a       no              veth315a5d9
                                                                vethb45bdb7
                                                                vethe9e8281
br-4c8d1d3ab5cf         8000.024246a2fbb5       no              vetha16ecfe
                                                                vethdbd76cb
                                                                vethf2c06fe
docker0                 8000.0242f46784a9       no
```

**Remarque :** docker0 est le pont par défaut de Docker

### Création des hosts : 


***

```
$ docker create -it --name stationA --hostname stationA --net br0 --cap-add NET_ADMIN alpine:latest /bin/sh
$ docker create -it --name stationB --hostname stationB --net br0 --cap-add NET_ADMIN alpine:latest /bin/sh
$ docker create -it --name stationC --hostname stationC --net br0 --cap-add NET_ADMIN alpine:latest /bin/sh
$ docker create -it --name stationD --hostname stationD --net br1 --cap-add NET_ADMIN alpine:latest /bin/sh
$ docker create -it --name stationE --hostname stationE --net br1 --cap-add NET_ADMIN alpine:latest /bin/sh
```

**Rappels :** L'option `--cap-add NET_ADMIN` permet au conteneur de pouvoir modifier ses propres interfaces. On pourrait aussi utiliser l'option `--privileged` qui est plus générale.

### Boot des hosts : 

***

```
                $ docker start stationA
                $ docker start stationB
                ...
```

### Le cas de la station C : 

*** 

La stationC appartient déjà au réseau 192.168.1.0/24 mais pas à 192.168.2.0/24 :

```
                $ docker network connect br1 stationC
```

### Mettre en place les adresses IP : 

***

```
                $ docker exec stationA ip addr add 192.168.1.10/24 dev eth0
                $ docker exec stationB ip addr add 192.168.1.20/24 dev eth0
                $ docker exec stationC ip addr add 192.168.1.30/24 dev eth0
                $ docker exec stationC ip addr add 192.168.2.10/24 dev eth1
                $ docker exec stationD ip addr add 192.168.2.20/24 dev eth0
		$ docker exec stationE ip addr add 192.168.2.30/24 dev eth0
```

### Activez le routage de C : 

*** 
```
                $ docker exec stationC echo 1 > /proc/sys/net/ipv4/ip_forward
```

### Mettre en place les tables de routage des stations : 

***

* Stations d'extrémitées X du sous réseau 192.168.1.0/24 :
```
                $ docker exec stationX ip route add 192.168.2.0/24 via 192.168.1.30
```
* Stations d'extrémitées X du sous réseau 192.168.2.0/24 :
```
                $ docker exec stationX ip route add 192.168.1.0/24 via 192.168.2.10
```

### Qu'est ce que Yane réutilise de cet exemple pour intégrer Docker ?

***
Cette question est importante. Yane doit pouvoir faire communiquer des technologies de virtualisation différentes. Par exemple les netns doivent pouvoir être en capacités de communiquer avec un conteneur Docker. Par conséquent les commandes `$ docker network` ne sont pas envisageables pour configurer les conteneurs Docker. En revanche yane utilise exactement la même technique qu'ici pour créer puis booter les stations.
Pour comprendre comment yane met en place des liens entre netns et conteneurs Docker il faut lire la page : [Netns et Docker](https://github.com/klara467/yane/wiki/Wiki-Enseignant-:-Comment-netns-et-docker-communiquent-ils-%3F)

### Script
***

```
#!/bin/bash
#-------------------------------------------------------------------------------------
#Kill and delete every container named stationX
echo Deleting remaining stations
docker container kill stationA stationB stationC stationD stationE 2> /dev/null
docker container rm stationA stationB stationC stationD stationE 2> /dev/null

#Delete every bridge named br0 or br1
echo Deleting remaining network
docker network rm br0 br1 2> /dev/null
#-------------------------------------------------------------------------------------

#Create bridges
echo Creating Briges...
docker network create -d bridge --subnet 192.168.1.0/24 br0 > /dev/null
echo br0 OK
docker network create -d bridge --subnet 192.168.2.0/24 br1 > /dev/null
echo br1 OK

#Create hosts
echo Creating Hosts...
docker create -it --name stationA --hostname stationA --net br0 --cap-add NET_ADMIN alpine:latest /bin/sh > /dev/null
echo StationA OK
docker create -it --name stationB --hostname stationB --net br0 --cap-add NET_ADMIN alpine:latest /bin/sh > /dev/null
echo StationB OK
docker create -it --name stationC --hostname stationC --net br0 --cap-add NET_ADMIN alpine:latest /bin/sh > /dev/null
echo StationC OK
docker create -it --name stationD --hostname stationD --net br1 --cap-add NET_ADMIN alpine:latest /bin/sh > /dev/null
echo StationD OK
docker create -it --name stationE --hostname stationE --net br1 --cap-add NET_ADMIN alpine:latest /bin/sh > /dev/null
echo StationE OK

#Boot hosts
echo Booting hosts...
docker start stationA > /dev/null
echo StationA started
docker start stationB > /dev/null
echo StationB started
docker start stationC > /dev/null
echo StationC started
docker start stationD > /dev/null
echo StationD started
docker start stationE > /dev/null
echo StationE started

#Connect C to br1
docker network connect br1 stationC

#Set IP addresses
echo Configurating IP...
docker exec stationA ip addr add 192.168.1.10/24 dev eth0
docker exec stationB ip addr add 192.168.1.20/24 dev eth0
docker exec stationC ip addr add 192.168.1.30/24 dev eth0
docker exec stationC ip addr add 192.168.2.10/24 dev eth1
docker exec stationD ip addr add 192.168.2.20/24 dev eth0
docker exec stationE ip addr add 192.168.2.30/24 dev eth0
echo IP configs OK

#Set routes
docker exec stationA ip route add 192.168.2.0/24 via 192.168.1.30
docker exec stationB ip route add 192.168.2.0/24 via 192.168.1.30
docker exec stationD ip route add 192.168.1.0/24 via 192.168.2.10
docker exec stationE ip route add 192.168.1.0/24 via 192.168.2.10

#Activate routing
echo Station C is now a router
docker exec stationC echo 1 > /proc/sys/net/ipv4/ip_forward

echo Si vous voulez interagir avec une station :
echo Run : $ docker attach station<ID_STATION>

```

## 2 - Exemple d'utilisation des images avec Docker

***

Nous allons pouvoir passer à présent à l'utilisation des images et comment on peut créer des conteneurs à partir de ces images. Pour ceci, nous allons expliquer pas à pas comment déployer un site HTML statique avec nginx.

**Script :** à la fin de cet exemple vous trouverez un script récapitulant les différentes commandes vu ici.

## Créer le répertoire

***


Lorsque l’on veut créer une image à partir d’un Dockerfile ( et autre fichiers ) , on doit mettre le Dockerfile dans le répertoire courant de notre projet, car lors du `$ docker build`, docker va chercher comme base de construction de l’image ce fichier, et n’exécutera rien si il ne le trouve pas. Si on veut ajouter d’autres fichiers pour la configuration de notre image, il faudra l’indiquer dans le Dockerfile, comme indiqué ci-dessus.
Comme notre exemple est assez simple, nous n’allons pas voir de Dockerfile très compliqué. On va donc se servir d’un Dockerfile dont les seules lignes sont  :

```
FROM nginx:alpine
COPY . /usr/share/nginx/html 
```

Rapidement, ici nous pouvons voir deux instructions : FROM et COPY . 
Les instructions Dockerfile sont la base du fichier. C’est à travers elles que va pouvoir se construire une image structurée. 

```FROM ```

va permettre de definir l’image de base qui sera utilisée ( ici, une image alpine ). Evidemment, cette instruction ne pourra être utilisée qu’une seule fois dans le Dockerfile, et est placée au début.

``` COPY [FROM] [TO] ```

va permettre de copier des fichiers depuis(from) notre machine locale vers(to) le conteneur Docker.  Dans notre exemple, on va donc copier le répertoire courant dans notre répertoire nginx/html de notre futur conteneur.

**Remarque :** si on modifie des lignes dans le Dockerfile et qu’on re-build l’image, seules les lignes à partir de la première modification seront ré-générées ( cela permet d’économiser du temps car on ne ré-génère pas tout le document ) .

Comme on veut déployer un site HTML, il nous faudra au moins un fichier html dans notre répertoire courant 
Prenons par exemple :

```
<!DOCTYPE html>
<html>
	<body>
		<div> Notre test a marché ! </div>
	</body>
</html>
```

Nous avons maintenant tous les fichiers dont nous allons avoir besoin. Notre répertoire courant doit ressembler à ça :

```
root@ubuntu:~/test-nginx$ ls
Dockerfile	html.html
```

## Construction de l’image

*** 

``` 
$ docker build -t test-ngninx .
```
Notre image vient d’être construite.

**Rappel : ** On peut le vérifier avec `$ docker images ` :

```
root@ubuntu:~/test-nginx$ docker images
REPOSITORY	TAG	IMAGE ID		CREATED		SIZE
test-nginx	latest	ee5a2fd1v56za	11 seconds ago	22.6MB
```

Ensuite, on lance le conteneur : 

```root@ubuntu:~/test-nginx$ docker run -d -p 80:80 test-nginx ```

On pourra vérifier que notre conteneur fonctionne bien en faisant :
 
```root@ubuntu:~/test-nginx$ curl localhost:80```

( d’où l’importance d’indiquer l’utilisation des ports dans le docker run )

## Script 

***
```
# !/bin/bash
#----------------------------------------
#apres avoir cree les fichiers dans le repertoire
#on construit l’image
$ docker build -t test-ngninx .
#on lance le conteneur
$ docker run -d -p 80:80 test-nginx
```

