Yane permet d'utiliser plusieurs technologies de virtualisation. Docker permet de virtualiser facilement différents systèmes d'exploitation. L'avantage et la différence de Docker par rapport aux namespaces est de pouvoir virtualiser l'hôte et ainsi de séparer l'intégralité du système de fichiers.

Docker peut se révéler très utile en enseignement car il permet de fournir un environnement de travail utilisable facilement et jetable. 
Docker nous permet, grâce à ses conteneurs , de faire de la virtualisation légère :
Les technologies de conteneurisation et de virtualisation permettent d’apporter une optimisation des investissements matériels et logiciels. En effet, les machines virtuelles et les conteneurs permettent d’avoir un environnement de travail complet sans avoir besoin de plus de matériel . 
La virtualisation permet via un hyperviseur ( une plate-forme de virtualisation permettant d’avoir plusieurs systèmes d’exploitation de fonctionner sur une même machine ) de simuler une ou plusieurs machines physiques et de les exécuter sous forme de machines virtuelles ( VM ) qui auront chacune un OS pour faire fonctionner les applications supportées. Les technologies de virtualisations les plus utilisées sont VMWare, Xen et KVM.
 
La différence avec la conteneurisation est que le conteneur fait directement appel à l’OS de la machine hôte ( physique ) pour exécuter ses applications. De ce fait, les conteneurs partagent le noyau de la machine hôte. Cette technologie n’a donc pas besoin d’hyperviseur pour gérer l’ensemble des machines virtuelles. La technologie de conteneurisation la plus connue et utilisée, est celle que l’on utilise : Docker. C’est la plus utilisée car la migration de conteneur d’une machine à une autre est très facile .

Docker va permettre de créer des conteneurs ( comme par exemple linux, ubuntu, python, etc .. ) qui vont être créés extrêmement rapidement car Docker n’aura pas à virtualiser les ressources mais seulement à créer une isolation des processus. Les ressources partagées avec le système hôte vont être les ressources CPU RAM et disque.

Lors des enseignements , il est important de montrer plusieurs technologies en une seule journée, ce qui est impossible à faire si l’on doit installer et exploiter l’ensemble des stacks logicielles pour chaque personne. Il est plus logique de vouloir montrer l’utilisation d’un logiciel plutôt que son installation. Avec Docker, il est possible de construire des images prêtes à être utilisées , et donc permettre de se concentrer pleinement sur les enseignements. 

## 1 - Fonctionnement de Docker

***

Rapidement, le fonctionnement de Docker est simple :
Docker va permettre de construire des conteneurs en superposant des couches logicielles. Certaines de ces couches vont être des images, qui pourront être trouvées sur un dépôt officiel de Docker, ou construites individuellement pour parvenir au résultat le plus proche de ce qu’on désire enseigner. Vous pouvez voir un exemple d’utilisation de ces images [ici](https://github.com/klara467/yane/wiki/Wiki-Enseignant-:-Exemples-avec-Docker)

Pour pouvoir émuler un réseau Docker vous devez d'abord [l'installer](https://docs.docker.com/engine/install/). Nous utiliserons ici la version communautaire de Docker 17.12.1-ce. La commande `$ docker version` donne la version de Docker.

Si vous souhaitez plus d'informations sur Docker :
* [documentation](https://docs.docker.com/)
* [forums](https://forums.docker.com/)
* Un (bref) man de docker existe !

## 2 - Les conteneurs ( container ) :

***

L'équivalent des hôtes dans yane sont les conteneurs dans Docker. Les conteneurs ne sortent pas de nulle part ! Ils sont construit à partir d'images. Avec Docker, comme on l’a déjà dit,  vous pouvez avoir accès à une multitude d'images différentes (ubuntu, debian, mysql, quagga, apache, etc...). Il existe des images "de base" (ubuntu, alpine, debian,...) à partir desquelles on peut construire des images plus élaborées en y ajoutant des packages, des fichiers de configurations, etc.

`$ docker build [OPTIONS] PATH | URL | -` 

Construit une image Docker à partir d’au moins un Dockerfile et ( mais pas obligatoirement ) autres fichiers de configuration ( yml, html, css , etc .. ) . Nous utiliserons cette commande pour créer un environnement de travail désiré. Après avoir créé un environnement qui nous satisfait, on pourra utiliser un docker push pour permettre aux étudiants d’y avoir accès ( voir plus loin ).

Ensuite, on peut vérifier que l’image a bien été créée avec : 
` $ docker images`

### Exemple :
```root@ubuntu:~/Documents$ docker build -t mydocker .
Sending build context to Docker daemon 3.072kB
Step 1/2 : FROM nginx:alpine
 ---> a6e2da33g49e
Step 2/2 : EXPOSE 90
 ---> Using cache
 ---> c946azd52c3d
Successfully built c946azd52c3d
Successfully tagged mydocker:latest
root@ubuntu:~/Documents$ docker images
REPOSITORY   TAG     IMAGE ID       CREATED       SIZE
mydocker     latest  c946azd52c3d   2 hours ago   22.6MB
```
L’argument « -t » permet de donner en nom à l’image ce qui suit.  
Le « . » est le répertoire où se trouve le Dockerfile , ici à la racine du projet.

**Remarque :** Chaque ligne d’un Dockerfile génère une couche ( appelée layer ) qui vient se superposer à la précédente pour enrichir l’image de fin, qui sera utilisée pour créer un conteneur.

Ici, le Dockerfile n’indiquait que deux choses : reprendre une image alpine ( FROM nginx:alpine ) et ouvrir le port 90 ( EXPOSE 90 ).
L’ID généré sera unique à cette image.

## 3 - La registry Docker

***

Comme nous l’avons dit précédemment, si l’on désire mettre cette image à la disponibilité des étudiants, on va pouvoir utiliser le Docker registry Hub. Cette registry Docker va permettre à ses utilisateurs d’effectuer des push et des pull pour déposer / récupérer des images pré-construites. Cela permet d’utiliser des images sans faire de docker build à chaque fois. Pour déposer une image, on fait simplement :

`$ docker push <NOM_IMAGE>`

**Remarque :** on peut donner un nom à notre image avec : `$ docker tag <NOM_AVANT> <NOM_APRES>`

L’image déposée par le docker push pourra être récupérée par n’importe qui avec un :

`$ docker pull <NOM_IMAGE OU URL_IMAGE>`

On peut vérifier au préalable si une image existe dans ce registry avec :
` $ docker search [OPTIONS] TERM`

On aura en retour toutes les images avec le nom disponibles.

## 4 - Quelques commandes 


***

### docker run
Utilisée : ` $ docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`

Instancie le conteneur en le créant.  Cette commande va démarrer le conteneur, afficher du contenu puis l’arrêter. Le daemon va aller chercher l’image demandée ( exemple ubuntu ) en local, sinon il va aller la chercher sur le registry Docker. Voici quelques arguments utiles :

| Options | Usage |
| ------- | ----- |
| -d  ( --detach )    | Permet de garder le conteneur allumé jusqu'à l'arrêt du service qu'il contient. |
| -p | Permet de définir l'utilisation de ports |
| --name | Permet de donner un nom au conteneur ( pas obligatoire ) |
| --net ( --network ) | Connecte un conteneur à un réseau ( --network=bridge est le mode par défaut ) |
| --link | Permet d'ajouter un lien vers un autre conteneur |


### docker start

Pour lancer un conteneur : 
`$ docker start [OPTIONS] <ID_CONTENEUR>` 

Yane n'utilise aucune option particulière avec cette commande .

### docker ps 

* `$ docker ps` : liste les conteneurs actifs
* `$ docker ps -a` : liste tous les conteneurs, actifs ou inactifs 

### docker stop / docker kill 
Pour arrêter un conteneur : 
* `$ docker stop <ID_CONTENEUR>`
* `$ docker kill <ID_CONTENEUR>`
 
La différence entre kill et stop est que kill ne sauvegardera pas l'état actuel du conteneur, contrairement à stop.
Un docker commit peut résoudre le problème de kill ;

### docker commit 
Utilisée : `$ docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]` 

Cette commande va permettre d’enregistrer les modifications des fichiers ou des paramètres du container ( on peut mettre ces modifications dans une nouvelle image si on le souhaite ).

### Exemple : 
Pour enregistrer les modifications, sans créer de nouvelle image. On peut utiliser cette commande en se trouvant dans le container , à condition de se rappeler l’ID !

```
root@ubuntu:~/Documents$ docker commit 001a236d5841
sha256:049e4f0d614fdb6a223f7d5f9ae70344a627a4129fcbfe1c00c5a7fbd799a1c2
```

Pour sauvegarder dans un autre conteneur : 
```
root@ubuntu:~/Documents$ docker commit 001a236d5841 newimage
sha256:f332c54f9355ad374771a6cbc8e36ba27c35e68ef927e6a6f5f161b1e30787b7
```
On peut de nouveau vérifier avec un docker images.
```
root@ubuntu:~/Documents$ docker images
REPOSITORY                           TAG       IMAGE ID       CREATED          SIZE
newimage                             latest    f332c54f9355   20 seconds ago   72.7MB
```

**Remarque :** yane utilise kill principalement pour sa rapidité

### docker exec

Cette commande sert à l'exécution de commandes dans le terminal du conteneur spécifié : 
`$ docker exec [OPTIONS] CONTAINER COMMAND [ARG…]` 

### Exemple : 

Afficher les interfaces du conteneur host-a : 
``` 
root@ubuntu:~/wiki-docker # docker container exec host-a ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

On peut aussi se servir de cette commande pour "rentrer" dans le conteneur , avec : `$ docker exec -ti <ID_CONTENEUR> bash

Où l'option -ti permet d'avoir un shell bash pleinement opérationnel et l'argument bash permet de démarrer la session bash.

### docker attach
Pour attacher la console d'un conteneur à notre terminal local : 

`$ docker attach [OPTIONS] CONTAINER`

L'utilisation de cette commande se limite à rattacher les entrées , sorties ,et/ou erreurs de notre terminal à un container en cours d’exécution .

## Faire communiquer les conteneurs entre eux 

Il est très important de savoir comment faire communiquer des conteneurs entre eux ( exemple d’utilisation : si l’on veut créer un serveur apache et sa base de donnée )

Pour faire cela, il faut seulement utiliser l’option `link parent:child` lors d’un docker run :

### Exemple : 
```
root@ubuntu:~/Documents$  docker run -it --name parent ubuntu
root@ubuntu:~/Documents$  docker run -it --name enfant --link parent:enfant ubuntu

```
Il va permettre de créer une relation parent:enfant entre deux conteneurs.

Maintenant que nous avons vu les commandes « de base » pour permettre aux conteneurs de bien fonctionner, il nous faut voir comment docker communique avec le réseau.

## 5 - Docker et le réseau 


***
Nous allons d’abord voir les fonctionnalités réseau par défaut, puis celles qui peuvent être utile lors de support de TP. 

Docker , par défaut, utilise NAT ( Network Address Translation ) pour se connecter au réseau.

Le driver bridge est le plus utilisé, car il est le réseau installé automatiquement avec Docker. Docker, à son installation, va créer un réseau bridge ( nommé bridge ) connecté à l’interface réseau docker0. Ce bridge est rattaché à un couple de cartes virtuelles veth. Dans ce couple, une des cartes sera utilisée par le conteneur, l’autre sera rattachée au bridge. Netfilter va réaliser l’opération de source NAT afin que le conteneur docker puisse accéder au réseau au travers de l’hôte.

On peut vérifier la connexion à docker0 avec : `$ ip addr show docker0`
Mais si l’on désire, on peut créer facilement un autre bridge et y rattacher un conteneur.

### Exemple : 

Création d'un réseau de type bridge appelé monreseau :
 
`$ docker network create --driver bridge monreseau` 

Lister les réseaux pour voir qu'il aie bien été créé : 

```root@ubuntu:~/Documents$ docker network ls
NETWORK ID   NAME        DRIVER    SCOPE
Z455DFC32669 monreseau   bridge    local
[...]
``` 

Connecter deux conteneurs conteneur1 et conteneur2 au réseau : 

`$ docker run -dit --name conteneur1 --network monreseau ubuntu` 
`$ docker run -dit --name conteneur2 --network monreseau ubuntu`

On peut aller voir dans la config réseau de monreseau pour vérifier que le conteneur soit bien relié à ce réseau .

### Commandes réseau

`$ docker network create [OPTIONS] <NAME_NETWORK>` 

Permet de créer un réseau ( sera surtout bridge car il n’a pas besoin d’une configuration spéciale )

`$ docker network ls` 
 
Permet de visualiser et lister les réseaux Docker

`$ docker network inspect <NAME_NETWORK> ` 

Permet de voir la configuration d’un réseau


**Remarque :** Si on rattache les deux conteneurs dans le même réseau mon-net ils pourront communiquer ensemble et bénéficier d’un DNS fournit par Docker.

`$ docker network connect <NETWORK_NAME> <CONTAINER_NAME>` 

Pour connecter un conteneur à un réseau ( si le conteneur n’est pas déjà créé , utiliser l’argument --network en le créant )

`$ docker network disconnet <NETWORK_NAME> <HOST_NAME>` 

Pour déconnecter un conteneur d’un réseau

`$ docker network rm <NETWORK_NAME> ` 

Attention, il faut d’abord déconnecter ( ou supprimer ) tous les containers de ce réseau avant de pouvoir le supprimer


On peut vérifier la connexion entre deux conteneurs reliés par le même réseau en faisant un ping entre eux deux. Prenons comme exemple notre réseau créé précédemment  :
 
On doit d'abord aller regarder dans la configuration réseau les adresses IP des conteneurs puis pinger le conteneur 2.
```
root@ubuntu:~/Documents$ docker network inspect monreseau
[...]
"Name": "conteneur1",
[...]
"IPv4Address": "172.21.0.2/16",
[...]
"Name": "conteneur",
[...] 
"IPv4Address": "172.21.0.3/16",
[...]

root@ubuntu:~/Documents$ docker exec conteneur1 ping -c 172.21.0.2
PING 172.21.0.3 (172.21.0.3): 56 data bytes
64 bytes from 172.21.0.3: seq=0 ttl=64 time=0.101 ms
```
Ca marche ! 
Nous venons donc d'apprendre comme connecter des conteneurs à un réseau. Voyons maintenant les différents moyens de faire communiquer les conteneurs.

La couche réseau de Docker peut permettre, en fonction du driver utilisé , aux containers de communiquer entre eux et/ ou avec le monde extérieur, ou pas du tout. Il existe 5 drivers principaux : bridge, none, overlay, macvlan et host. 

Pour faire simple :
* Le driver bridge permet au containers de ne communiquer qu’entre eux, et de ne pas être accessible depuis l’extérieur ( cela peut être modifié via le mappage de port )
* Le driver none n’autorise aucune communication interne et externe avec le conteneur. ( ce driver ne possède que l’interface réseau loopback )
* Le driver host permet aux containers de communiquer entre eux et avec l’extérieur , de par le fait que ce réseau permet aux containers d’avoir la même interface que l’hôte.
* Le driver overlay permet une mise en réseau distribuée entre plusieurs hôtes possédant le moteur Docker.
et enfin ,
* Le driver macvlan ( le plus efficace si on utilise des applications demandant à être connectées au réseau physique ) va permettre d’attribuer une adresse MAC aux containers , ce qui le « transforme » en périphérique physique sur notre réseau

Malheureusement docker network gène le fonctionnement de yane. Pour éviter cela on va utiliser le type de réseau none.

### Exemple :

Pour créer un conteneur qui ne sera pas rattaché au pont docker0 : 

`$ docker create -it --privileged --name host-b --net br0 alpine` 

## 6 - Et maintenant ?

***

Pour un exemple complet d'une utilisation de Docker voir [ici](https://github.com/klara467/yane/wiki/Wiki-Enseignant-:-Exemples-avec-Docker). Pour une meilleure idée de notre utilisation de docker avec yane je vous invite à aller voir le fichier : ExempleDockerNamespace.md. Vous pourrez découvrir comment yane interconnecte un docker avec un namespace.

Vous pouvez également aller voir le fichier ExempleDocker1.md pour un exemple d'un réseau plus complexe avec docker (Docker uniquement).
