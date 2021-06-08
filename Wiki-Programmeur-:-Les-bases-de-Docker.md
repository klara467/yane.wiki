Yane permet d'utiliser plusieurs technologies de virtualisation. L'une des plus connues est Docker. Docker permet de virtualiser facilement différents systèmes d'exploitation. L'avantage et la différence de Docker par rapport aux namespaces est de pouvoir virtualiser l'hôte et ainsi de séparer l'intégralité du système de fichiers.

En effet, Docker nous permet, grâce à ses conteneurs , de faire de la virtualisation légère :

Un conteneur est un processus ( ou ensemble de processus ) qui sera isolé du reste du système. Il partagera alors seulement ses ressources CPU , RAM et disque avec le système hôte.
Le point positif d’utiliser les conteneurs est donc d’avoir un démarrage conteneur plus rapide ( car il ne s’agit que d’une isolation, et non pas d’une virtualisation des ressources comme dans une VM ) , ainsi que l’espace alloué au conteneur, qui sera bien moindre.


Pour pouvoir émuler un réseau Docker vous devez d'abord l'installer. Nous utiliserons ici la version communautaire de Docker 17.12.1-ce. La commande `docker version` donne la version de Docker.
Si vous souhaitez plus d'informations sur Docker :
* [documentation](https://docs.docker.com/)
* [forums](https://forums.docker.com/)
* Un (bref) man de docker existe !

## 1 - Les conteneurs (container) 

### docker create 

Pour créer un conteneur à partir d'une image mais ne pas le lancer :

`$ docker create [OPTIONS] IMAGE [COMMAND] [ARG...]`

Je ne vais citer que les options utilisées par yane :

| OPTIONS | USAGE |
| ------- | ----- |
| -i | Permet de garder l'entrée standard ouverte même si le conteneur n'est pas attaché |
| -t | Alloue un pseudo TTY |
| --name | Assigne un nom au conteneur |
| --hostname | Défini l'host name du conteneur |
| --privileged | Donne des privilèges étendus |
| --network | Connecte le conteneur au réseau (none pour le connecter à aucun réseau) |

Les options `-i`, `-t` combinées, permettent lorsque le conteneur est attaché, d'avoir accès à un terminal.

Plus en détail, cette commande crée une couche de conteneurs modifiables sur l’image spécifiée. Elle prépare ensuite cette couche à être lancée, avec un `$ docker start <ID_CONTENEUR>`.  

On peut mettre comme alternative à cette commande le `$ docker run -d` qui va aussi créer un conteneur à partir d’une image mais qui va le démarrer automatiquement, ce qui peut ne pas être l’objectif recherché.  On préférera utiliser `$ docker create` quand on veut configurer la configuration d’un conteneur en avance pour qu’il soit prêt quand on veut l’utiliser. 

Le statut initial du conteneur restera «Created» tant qu’il ne sera pas lancé. Lorsqu’il a été lancé au moins une fois, si il est à l’arrêt, son statut sera : « Exited ». Sinon ,il est « Up »
On peut voir les différents états : 

```
root@ubuntu:~/Documents$ docker ps -a
CONTAINER ID   IMAGE                  COMMAND        CREATED                 STATUS         PORTS                NAMES
93e0d3703eaf   hello-world        "/hello"           2 seconds ago      Created                              feynman
003a623b5801   ubuntu             "/bin/bash"       A minute ago       Exited (0) 35 seconds ago    ammet
e3388619f68e   bc6a9881f238  "/bin/sh -c 'service…"   3 weeks ago          Up 12 minutes               0.0.0.0:8000->90/tcp   bold_blackburn
```

### Exemple 

Créer un conteneur nommé host-a, "attachable", avec des privilèges, à partir de la dernière image alpine :

```
root@ubuntu:~/Documents$ docker container create -it --name host-a --privileged alpine:latest
7ddbc5a57c28535b689951e6af09d4bd0cb21d51ea0fb9a9b7552cc2372574a0
```

Nous allons avoir en retour l’ID complet du conteneur. Mais nous n’utiliserons pas cet ID  lorsque nous devons supprimer , modifier ou rentrer dans notre conteneur. Nous utiliserons l’ID trouvé avec `$ docker ps`.

**Remarque :** Cette commande va effectuer un `pull` si il ne trouve pas l'image en local.	
Le pull ira se servir dans la registry Docker Hub qui contient plusieurs images déjà pré-construites.
Nous expliquons plus loin en détail cette commande.

### docker container ls /docker ps 

* Pour lister tous les conteneurs actifs :

`$ docker container ls`

* Pour lister tous les conteneurs (même ceux à l'arrêt) :

`$ docker container ls -a`



### docker  run / docker  start 
Pour lancer un conteneur :

`$ docker start [OPTIONS] <ID_CONTENEUR>`

Yane n'utilise aucunes options particulières avec `docker start`.
Cette commande n’est utilisée que dans le cas où le container est créé, et qu’il est en statut « Exited » ou « Created »

Pour créer et lancer un conteneur :

`$ docker run [OPTIONS] IMAGE [COMMAND] [ARG…]`


Ici, le daemon va aller chercher si l’image demandée ( exemple : hello-world ) est disponible en local, sinon il va chercher dans la registry Docker officielle, où il y a plein d’images Docker prés-définies utilisables ( Ubuntu, Nginx , etc.. )

On peut vérifier au préalable qu’une image existe dans la registry Docker avec:

`$ docker search [OPTIONS] TERM`

Les options de `docker  run`  sont globalement celles de `docker create` et de `docker start` combinées, voici quelques options principales :

| OPTIONS | USAGE |
| ------- | ----- |
| -d ( --detach ) | Démarre le container en mode détaché. Permet de garder le container allumé jusqu’à l’arrêt du service qu’il contient. Cet argument « detach » le container du processus principal de la console pour permettre de lancer plusieurs containers. |
|-p ( --publish ) | Permet de définir l’utilisation de ports |
| --name | Permet de donner un nom au container ( pas obligatoire, le daemon peut générer une série de chiffres/ nombres aléatoires pour remplacer ) |
| --net ( --network ) | Connecte un container à un réseau ( --network=bridge est le mode par défaut ) |
| -- link | Permet d’ajouter un lien vers un autre conteneur  |

Nous allons voir un peu plus en détails l'option `--link` ( voir [ici](https://github.com/klara467/yane/wiki/Wiki-Enseignant-:-Les-bases-de-Docker) pour un exemple d'utilisation ).


Cette option va générer trois variables /entrées :

* une variable DB_NAME
* des variables réseaux ( 3 pour chaque port d’écoute du conteneur base de 	donnée )
* une entrée dans etc/host/ du conteneur

Elle va donc permettre vont permettre au conteneur application de trouver son conteneur de base de donnée grâce à sa variable d’environnement qui ira chercher dans l’entrée /etc/hosts du conteneur.

### docker exec 

Une fois un conteneur lancé. Pour exécuter une commande dans celui-ci :

`$ docker exec [OPTIONS] CONTAINER COMMAND [ARG...]`

On a déjà expliqué cette commande [ici](https://github.com/klara467/yane/wiki/Wiki-Programmeur-:-Comment-netns-et-Docker-communiquent-ils-%3F). Elle agit exactement comme `$ ip netns exec`.
Elle sert également à « rentrer » dans le container :
`$ docker exec -ti <container_ID> bash`

L’option `-ti` permet d’avoir un shell bash pleinement opérationnel et l’argument `bash` permet de démarrer la session bash. La commande s’utilise principalement de cette façon 

### Exemple 

Afficher les interfaces du conteneur host-a :
```
root@ubuntu:~/Documents$ docker container exec host-a ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

## docker stop / docker kill 

Pour arrêter un conteneur :

`$ docker stop <ID_CONTENEUR>`
ou

`$ docker kill <ID_CONTENEUR>`

La différence entre kill et stop est que `kill` ne sauvegardera pas l'état actuel du conteneur, contrairement à `stop`.

Un `docker commit` peut résoudre le problème de kill : 

## docker commit

`$ docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]`

Car il va permettre d’enregistrer les modifications des fichiers ou des paramètres du conteneur ( on peut mettre ces modifications dans une nouvelle image si on le souhaite ). Le conteneur qui sera enregistré et ses processus seront alors mis en pause pendant que l’image est enregistrée. Cela réduira la probabilité d’avoir de la corruption de données lorsqu’on sauvegarde les données. On peut désactiver cette option en rajoutant l’option --pause=false

### Exemple 

Pour enregistrer les modifications ( on peut utiliser cette commande en se trouvant dans le container , à condition de se rappeler l’ID ! ) :

```
root@ubuntu:~/Documents$ docker commit 003a623b5801
sha256:049e4f0d614fdb6a223f7d5f9ae70344a627a4129fcbfe1c00c5a7fbd799a1c2

```

Pour sauvegarder dans un autre container :

```
root@ubuntu:~/Documents$docker commit 003a623b5801 newimage
sha256:f332c54f9355ad374771a6cbc8e36ba27c35e68ef927e6a6f5f161b1e30787b7
```
et pour vérifier notre commit : 
```root@ubuntu:~/Documents$ docker images
REPOSITORY                           TAG       IMAGE ID       CREATED          SIZE
newimage                             latest    f332c54f9355   20 seconds ago   72.7MB
```

On peut bien voir qu'une nouvelle image a été ajouté !

**Remarque :** yane utilise `kill` principalement pour sa rapidité.

### docker rm 

Pour supprimer un conteneur :

`$ docker rm <ID_CONTENEUR>`

Si on souhaite faire un nettoyage complet de Docker de notre système , on fera:

`$ docker system prune`
**Attention** en utilisant cette commande car tous les conteneurs, réseaux , images et volumes qui ne sont pas utilisés seront supprimés définitivement !

### docker attach 

Pour attacher la console d'un conteneur à notre terminal :

`$ docker attach [OPTIONS] CONTAINER`

L’utilisation de cette commande se limite à rattacher les entrées , sorties ,et/ou erreurs de notre terminal à un conteneur en marche .
La visualisation et le contrôle ( de manière interactive ) de la sortie en cours sont alors plus facile car les commandes « s’exécutent directement dans notre terminal »

Maintenant que l’on en connaît un peu plus sur les conteneurs de Docker et que l’on peut dire qu’on se débrouille bien avec, il nous faut apprendre à créer des images nous-mêmes pour pouvoir créer le container comme on le veut.

## 2 - Les images 
*** 


L'équivalent des hôtes dans yane sont les conteneurs dans Docker. Les conteneurs ne sortent pas de nulle part ! Ils sont construit à partir d'images. Avec Docker, comme on l’a déjà dit,  vous pouvez avoir accès à une multitude d'images différentes (ubuntu, debian, mysql, quagga, apache, etc...). Il existe des images "de base" (ubuntu, alpine, debian,...) à partir desquelles on peut construire des images plus élaborées en y ajoutant des packages, des fichiers de configurations, etc. En plus de cela le dockerhub permet à la communauté Docker de partager ces images. Grâce au DockerHub on peut réutiliser le travail d'un autre afin d'obtenir des images stables et testées par la communauté.
La construction d'images doit être maîtrisée pour utiliser yane avec Docker.


### docker images / docker image ls 

Ces deux commandes listent toutes les images que votre système a en local :

* `$ docker images`	→ montre toutes les images (sauf intermédiaires ), leur référentiel , tags et leur volume

* `$ docker images ls`	→ liste les images présentent sur la machine

* `$ docker images -a`	→ voir l’ensemble des images en local sur la machine


### docker image pull 

Imaginons qu'en vous baladant sur DockerHub vous avez repéré une image intéressante. Il est possible de la récupérer en local avec :

`$ docker image pull <REPOSITORY>:<TAG>`

Par exemple si on veut récupérer l'image python version 3.5 on fait : 

`$ docker image pull python:3.5`


### docker commit 

`$ docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]`
Comment expliqué précédemment, on va créer une nouvelle image à partir des modifications d’un conteneur.
 
### docker image build 

`$ docker image build --tag <TAG> <DIR>`
Cette commande permet de construire une nouvelle image à partir d'un fichier Dockerfile.

### Exemple 
```
root@ubuntu:~/Documents$ ls -l
total 8,0K
-rw-r--r-- 1 sdaste sdaste 103 févr.  7 09:51 Dockerfile
root@ubuntu:~/Documents$ docker image build --tag exemple .
```

Le « . » va nous permettre d’indiquer que l’image doit être construite à partir du répertoire courant ( ce répertoire doit contenir un Dockerfile, et être la racine du projet ) 

**Remarque :** On peut remplacer "." par un chemin

Maintenant nous allons nous intéresser aux réseaux.

## 3 - Les réseaux 

La couche réseau de Docker peut permettre, en fonction du driver utilisé , aux containers de communiquer entre eux et/ ou avec le monde extérieur, ou pas du tout. Il existe 5 drivers principaux : bridge, none, overlay, macvlan et host. 

Pour faire simple :
* Le driver `bridge` permet au containers de ne communiquer qu’entre eux, et de ne pas être accessible depuis l’extérieur ( cela peut être modifié via le mappage de port )
* Le driver `none` n’autorise aucune communication interne et externe avec le conteneur. ( ce driver ne possède que l’interface réseau loopback )
* Le driver `host` permet aux containers de communiquer entre eux et avec l’extérieur , de par le fait que ce réseau permet aux containers d’avoir la même interface que l’hôte.
* Le driver `overlay` permet une mise en réseau distribuée entre plusieurs hôtes possédant le moteur Docker.
et enfin;
* Le driver `macvlan` ( le plus efficace si on utilise des applications demandant à être connectées au réseau physique ) va permettre d’attribuer une adresse MAC aux containers , ce qui le « transforme » en périphérique physique sur notre réseau

Le driver `bridge` est le plus utilisé, car il est le réseau installé automatiquement avec Docker. Docker, à son installation, va créer un réseau bridge ( nommé bridge ) connecté à l’interface réseau `docker0`. 
On peut vérifier cette connexion avec :

`$ ip addr show docker0`
Par défaut lorsqu'un conteneur est lancé il est relié au pont `docker0`, et donc au réseau `bridge.  `

### Ces réseaux sont manipulables par docker avec :
* Vous pouvez visualiser et lister les réseaux Docker :

`$ docker network ls`

* Vous pouvez voir la configuration d’un réseau  :

`$ docker network inspect <NAME_NETWORK>`

* Vous pouvez connecter un conteneur à un réseau ,
      si il est déjà créé :

`$ docker network connect <NETWORK_NAME> <CONTAINER_NAME>`
/	si il n’est pas déjà créé :

`$ docker run -dit --name <CONTAINER_NAME> --network <NETWORK_NAME> <HOST_NAME>`

* Vous pouvez déconnecter un conteneur :

`$ docker network disconnet <NETWORK_NAME> <HOST_NAME>`

* Vous pouvez supprimer un réseau :

`$ docker network rm <NETWORK_NAME> `

**Attention :** il faut d’abord déconnecter ( ou supprimer ) tous les conteneurs de ce réseau avant de pouvoir le supprimer

Après avoir supprimé un réseau, il faut reconnecter les conteneurs qui étaient auparavant connectés à ce réseau ( sinon ils se retrouvent sans réseau ! ) avec:

`$ docker network connect bridge <HOST_NAME>`

Si erreur, on peut vérifier si les containers ont reçus la bonne IP lors du changement de réseau ( il faudra avoir récupéré l’IP avant le changement et vérifier si elle correspond ) :

`$ docker inspect -f ‘{{.Name}} – {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}’ $(docker ps -aq)`

* Vous pouvez créer d'autres réseaux :

`$ docker network create [OPTIONS] <NAME_NETWORK>`

L’option la plus courante avec cette commande est `--driver <DRIVER TYPE>` qui permettra de définir le type de driver utilisé:


```$ docker network create –driver bridge namenetwork```

Mais attention, il n’y a que le driver `bridge` qui fonctionne sans besoin de configuration, pour tout autre driver il y a des besoins de configuration plus ou moins importants. 

Par exemple, pour `overlay`; on a besoin : 
* d'un accès à une key-value database
* d’un cluster d’hôtes avec une connectivité au key-value store
* d’un engine daemon correctement configuré sur chaque hôte du cluster ). 

Ce qui peut parître lourd à configurer surtout si on veut seulement un petit réseau rapide pour s'entraîner. Aussi, on ne peut qu’utiliser mais pas créer un réseau `host` , car on utiliserai l’interface de notre machine hôte.

Malheureusement `docker network` gène le fonctionnement de yane. Pour éviter cela on va utiliser le type de réseau `none`.

Il faudra créer tous les conteneurs de cette manière pour les créer non rattachés au pont docker0 : 

`$ docker create -it --privileged --name host-b --net br0 alpine`

## 4 - Et maintenant ?

Pour un exemple complet d'une utilisation de Docker voir [ici](https://github.com/klara467/yane/wiki/Wiki-Programmeur-:-Un-exemple-Docker). Pour une meilleure idée de notre utilisation de docker avec yane je vous invite à aller voir le fichier : ExempleDockerNamespace.md. Vous pourrez découvrir comment yane interconnecte un docker avec un namespace.
Vous pouvez également aller voir le fichier ExempleDocker1.md pour un exemple d'un réseau plus complexe avec docker (Docker uniquement).


