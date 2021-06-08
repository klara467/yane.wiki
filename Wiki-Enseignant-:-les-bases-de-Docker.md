Yane permet d'utiliser plusieurs technologies de virtualisation. Docker permet de virtualiser facilement différents systèmes d'exploitation. L'avantage et la différence de Docker par rapport aux namespaces est de pouvoir virtualiser l'hôte et ainsi de séparer l'intégralité du système de fichiers.

Docker peut se révéler très utile en enseignement car il permet de fournir un environnement de travail utilisable facilement et jetable. 
Docker nous permet, grâce à ses conteneurs , de faire de la virtualisation légère :
Les technologies de conteneurisation et de virtualisation permettent d’apporter une optimisation des investissements matériels et logiciels. En effet, les machines virtuelles et les conteneurs permettent d’avoir un environnement de travail complet sans avoir besoin de plus de matériel . 
La virtualisation permet via un hyperviseur ( une plate-forme de virtualisation permettant d’avoir plusieurs systèmes d’exploitation de fonctionner sur une même machine ) de simuler une ou plusieurs machines physiques et de les exécuter sous forme de machines virtuelles ( VM ) qui auront chacune un OS pour faire fonctionner les applications supportées. Les technologies de virtualisations les plus utilisées sont VMWare, Xen et KVM.
 
La différence avec la conteneurisation est que le conteneur fait directement appel à l’OS de la machine hôte ( physique ) pour exécuter ses applications. De ce fait, les conteneurs partagent le noyau de la machine hôte. Cette technologie n’a donc pas besoin d’hyperviseur pour gérer l’ensemble des machines virtuelles. La technologie de conteneurisation la plus connue et utilisée, est celle que l’on utilise : Docker. C’est la plus utilisée car la migration de conteneur d’une machine à une autre est très facile .

Docker va permettre de créer des conteneurs ( comme par exemple linux, ubuntu, python, etc .. ) qui vont être créés extrêmement rapidement car Docker n’aura pas à virtualiser les ressources mais seulement à créer une isolation des processus. Les ressources partagées avec le système hôte vont être les ressources CPU RAM et disque.

Lors des enseignements , il est important de montrer plusieurs technologies en une seule journée, ce qui est impossible à faire si l’on doit installer et exploiter l’ensemble des stacks logicielles pour chaque personne. Il est plus logique de vouloir montrer l’utilisation d’un logiciel plutôt que son installation. Avec Docker, il est possible de construire des images prêtes à être utilisées , et donc permettre de se concentrer pleinement sur les enseignements. 

## 1 - Fonctionnement de Docker
Rapidement, le fonctionnement de Docker est simple :
Docker va permettre de construire des conteneurs en superposant des couches logicielles. Certaines de ces couches vont être des images, qui pourront être trouvées sur un dépôt officiel de Docker, ou construites individuellement pour parvenir au résultat le plus proche de ce qu’on désire enseigner. Vous pouvez voir un exemple d’utilisation de ces images [ici](https://github.com/klara467/yane/wiki/Wiki-Enseignant-:-Exemples-avec-Docker)

Pour pouvoir émuler un réseau Docker vous devez d'abord [l'installer](https://docs.docker.com/engine/install/). Nous utiliserons ici la version communautaire de Docker 17.12.1-ce. La commande `$ docker version` donne la version de Docker.

Si vous souhaitez plus d'informations sur Docker :
* [documentation](https://docs.docker.com/)
* [forums](https://forums.docker.com/)
* Un (bref) man de docker existe !

## 2 - Les conteneurs ( container ) :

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
Step 2/2 : COPY . /usr/share/nginx/html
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
