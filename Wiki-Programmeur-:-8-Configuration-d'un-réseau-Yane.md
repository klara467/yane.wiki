yane utilise les fichiers `yaml` pour décrire un réseau. La syntaxe est donc simple et lisible, c’est le point positif ! Le but de ce document est de la décrire

## Description générale

***

On décrit un réseau avec les lignes suivantes :
```yaml
network :
  name: toto
  version: 1.0
```
On fait rentrer les items `name` et `version` dans la valeur de network. Ici notre réseau a donc le nom toto et est la version 1.0 .

## Les hôtes

***

Pour avoir un réseau fonctionnel, il nous faut ajouter des hôtes à ce réseau.

La liste des hôtes est introduite par la ligne suivante
```yaml
  host:
```

Puis chaque hôte est défini par une entrée telle que :
```yaml
    -
      name: m1
      mode: docker | netns
      image: default
      files: as1/etc:/etc

```
Les deux premiers champs sont obligatoires : le champ `name` donne bien sûr le nom de l'hôte, le `mode  précise l'outil de virtualisation qui est utilisé, soit docker ou netns.

Le champ image n'est valable que pour les docker ( `mode:` docker implique `image:` ). Il permet de préciser une variante du système. Une image par défaut peut être utilisée avec `image: default` (image Alpine).

Le champ `files` permet de définir un ensemble de fichiers et / ou de répertoires qui seront copiés dans l'hôte avant son démarrage.

Si l'on souhaite démarrer un réseau avec plusieurs hôtes, il est légitime de vouloir que chacun dispose d'une configuration différente. Le nom fournit à la description de l'hôte et les adresses IP attribuées à la création des liens sont un premier outil.
S'il n'est pas suffisant, des fichiers de configuration peuvent être spécifiés qui seront copiés au sein d'un hôte avant son démarrage. C'est ce que nous allons décrire dans la prochaine section.
Copie de fichiers
Malheureusement, les différents outils de virtualisation ont des comportements différents en la matière.
### Le mode netns
Pour un hôte de type `netns`, les fichiers à recopier sont décrits par une ligne `files : src:dst`, où `src` est le nom d'un fichier (ou répertoire) dans le système de l'hôte (ce nom est relatif au répertoire courant) et `dst` est le nom (absolu) d'un répertoire dans l'hôte.
Le fichier sera donc copié (et ce de façon récursive, donc si c'est un répertoire, son contenu sera copié avec lui) dans l'hôte avant le boot de ce dernier.
Les fichiers copiés sont détruits à l'arrêt de l'hôte.
Par défaut, le fichier de configuration de `yane` contient les lignes suivantes
```yaml
netns :                                                                                                                                                                                                             
  default:                                                                                                                                                                                                          
    -                                                                                                                                                                                                               
      files: %n/etc:/                                                                                                                                                                                               
```
Ce qui signifie que, par défaut le répertoire `etc` contenu dans le répertoire du nom de chaque hôte `netns` est recopié avant le boot.


**Note :** le mode `netns` est en fait un outil d'isolation avec une portée relativement limitée (ce qui en fait son intérêt : il est très léger). De ce fait il est assez difficile d'avoir des fichiers spécifiques aux hôtes dans ce mode de fonctionnement.
À titre d'exemple, voici le fichier de description du réseau que vous trouverez dans le répertoire `examples/netnsetc`

```yaml
network :
  name: netnsetc
  version: 1.1
  hosts:
    - rt-a
    - rt-b

  links :
    - rt-a:v0:192.168.10.1/24!rt-b:v0:192.168.10.2/24

  consoles :
    - all
```
Vous remarquerez que rien n'est défini concernant les fichiers de configuration. Cependant deux répertoires, `rt-a` et `rt-b` ont été créés contenant chacun un répertoire etc.
Ainsi, si vous lancez la simulation, vous trouverez dans chaque hôte un fichier `/etc/hosts` différent, permettant de nommer les deux machines.
### Lancement d'un script au démarrage
***

Cette option permet d'exécuter une commande sur un hôte après le démarrage de cet hôte. Elle se configure par une option `init : cmd`.
Naturellement, la commande `cmd` doit être exécutable dans l'hôte en question.
À tire d'exemple, le fichier de configuration par défaut stipule
```yaml
netns :
  default:
    -
      init: /etc/yane-guest-init %n
```
Ainsi c'est le fichier `/etc/yane-guest-init`, s'il existe, qui est lancé au démarrage d'un `netns`.
Dans le répertoire `examples/netnsetc` un fichier `rt-a/etc/yane-guest-init` a été créé. Vous pouvez l'observer et vérifier le bon fonctionnement.


## Les liens

Dans un réseau, des hôtes, c'est bien, mais avec des liens, c'est mieux ! Ils sont définis avec la syntaxe suivante : 

 ```yaml
 links :
```

Puis chaque lien est décrit ainsi :

```yaml
    - host-a:v0:192.168.10.10/24!host-b:v0:192.168.10.4/24
```

Avec la syntaxe suivante : `sh:si[:sa]!dh:di[:da]` où
* `sh` et `dh` sont les noms des hôtes (ou ponts) source et destination, respectivement ;
* `si` et `di` sont les interfaces de `sh` et `dh`, respectivement, à relier ;
* `sa` et `da` sont les adresses IPv4 à attribuer à `si` et `di`, respectivement.
      
Les adresses sont facultatives.
Notons que les liens peuvent également être décrits dans les ponts (voir la description des ponts pour cela)

## Les ponts

Un pont permet de relier plusieurs interfaces. Ils sont mis en œuvre au travers des outils Linux de gestion des ponts. On pourra donc utiliser toutes les fonctionnalités liées à ces outils.
Un pont est décrit de la façon suivante
```yaml
  bridges :
    -
      name: jeff
      interfaces: host-a:v0:192.168.1.1/24!host-b:v0:192.168.1.2/24!host-c:v0:192.168.1.3/24
```

La variable `name` est évidemment le nom du pont.

`interfaces` permet de lister les hôtes reliées au pont. Les interfaces correspondantes sur le pont sont créées automatiquement. Cette variable est composée d'une liste, séparée par des `!` d'interfaces sous la forme `h:i[:a]` (avec la même syntaxe qu'une variable de type link).

## Les interfaces
On peut réussir à configurer simplement des interfaces réseaux, avec la syntaxe suivante :
```yaml
ethernets:
```
Voici un exemple pour que l’interface eth0 puisse obtenir une adresse par DHCP :
```yaml
	eth0:  
		dhcp4: true
```
On peut aussi connecter plusieurs interfaces grâce au DHCP. Il suffit de spécifier une métrique pour les routes connectées par DHCP, pour s’assurer qu’une certaine route sera choisie plutôt qu’une autre.
On peut aussi configurer une adresse IP statique :
```yaml
ethernets:
	eth0:
		addresses:
			- 10.10.10.2/24
		gateway4: 10.10.10.1
		nameservers:
			search:  [mydomain, otherdomain]
			addresses: [10.10.10.1, 1.1.1.1]
```
Ici on a aussi rajouté les informations sur la gateway et le DNS, mais ce n’est pas obligatoire.

Les options de configurations les plus courantes pour le réseau sont :

| OPTIONS | USAGE |
| ------- | ----- |
| addresse | Une liste d'adresses IP à affecter à une interface. Le format utilisé est CIDR |
| gateway4 | Représente l'adresse IP de la passerelle IPv4 locale |
| dhcp4 | Définir l'utilisation de DHCP pour IPv4 ( true ou false ) |
| dhcp6 | Définir l'utilisation de DHCP pour IPv6 ( true ou false ) |

## La connexion réseau

Il est possible de se connecter à un réseau sans-fils ouvert ( à condition qu’il ne soit pas sécurisé par un mot de passe ) en spécifiant le point d’accès :
```yaml
wifis:
	wl0:
		access-points:
			opennetwork: {}
		dhcp4: yes
```

On peut aussi se connecter à des réseaux personnels WPA ou entreprises WPA sans-fil. La configuration se fait de la même manière que celle `ethernets`. Il faut simplement rajouter le mot de passe et le point d’accès sans-fil. 

## Les consoles

Certaines de vos simulations peuvent atteindre plusieurs dizaines de machines. Par conséquent ouvrir 30 xterm différents peut être très fatiguant. Yane vous offre plusieurs possibilités pour afficher vos machines grâce à la syntaxe du fichier yane.yml.

### Syntaxe

Dans le fichier yane.yml vous pouvez décrire la vue que vous désirez de façon précise pour chaque hôte grace à la balise consoles :

**Rappel :** les tabulations dans ce fichier doivent se faire par des espaces , mais ne pas être oubliées pour autant !

```yaml
consoles:
  - all
```

Cette syntaxe permet d'obtenir un terminal pour chaque machine.
```yaml
consoles:
  -
    host: __HOST-NAME__
    mode: xterm
```

Grâce au mode `xterm` vous pouvez choisir d'afficher qu'un nombre limité de terminaux.
```yaml
consoles:
  -
    host: __HOST-NAME__
    mode: tmux
    session: __NAME__

```
Avec le mode `tmux` vous pouvez choisir de regrouper certain terminaux en session.
```yaml
host 
```

Cette balise doit être suivi du nom d'un hôte décrit sous la balise `host`. Si ce nom ne correspond aucun hôte votre terminal ne s'affichera pas.

```yaml
mode
```

Cette balise doit être suivi du nom d'un mode de console. Voici une liste exhaustive :
* tmux
* xterm


Vous pouvez rajouter des modes de consoles.

```yaml
session:
```

Cette balise n'est pertinente que pour les consoles de type `tmux`. En effet `tmux` utilise la notion de session pour regrouper différent panneaux. Vous pouvez grâce à cette balise définir des groupes de terminaux. Et ainsi trier vos terminaux pour un meilleur lisibilité.

**Par exemple :** vous pouvez réunir sous une même session `tmux` toutes les consoles des routeurs de votre réseau et sur une autre session toutes les machines d'extrémités. Pour cela il vous suffit de donner le même nom de session aux hôtes concernés.

```yaml
-all
```

Pour obtenir rapidement un terminal pour chaque machine vous pouvez utiliser le flag `all`. Par défaut yane va ouvrir une console `xterm` pour chaque hôte : 
**Exemples**
* 2 sessions tmux :  `routers` et `users` :

```yaml
consoles:
-
    host: r1
    mode: tmux
    session: routers
  -
    host: r2
    mode: tmux
    session: routers
  -
    host: a
    mode: tmux
    session: users
  -
    host: b
    mode: tmux
    session: users
```
* Vous pouvez mixer xterm et tmux :

```yaml

consoles:
  -
    host: r1
    mode: xterm
  -
    host: r2
    mode: xterm
  -
    host: a
    mode: tmux
  -
    host: b
    mode: tmux
    session: users
```
* Un bon exemple de l'utilisation du mode tmux est l'exemple [ospf-1](https://github.com/klara467/yane/tree/master/examples/ospf-1).

**Pour aller plus loin**
Il existe actuellement 2 modes de consoles : tmux et xterm. Vous pouvez obtenir plus d'aide sur le fonctionnement de ces programmes : [tmux](https://github.com/tmux/tmux/wiki), [xterm](https://wiki.archlinux.org/title/Xterm).

## Les services
Un exemple d'utilisation de services peut être observé [ici](https://github.com/klara467/yane/tree/master/examples/dnsmasq-1). Dans yane les services permettent de fournir internet, dns, dhcp, aux différentes machines. Dans sa version actuelle yane ne fourni qu'un seul type de services : dnsmasq. Celui-ci est cependant capable de fournir dns et dhcp à votre réseau yane. Pour ajouter un service à votre réseau vous devez spécifier dans votre fichier yane.yml plusieurs paramètres (tous obligatoires) :

* `name`
      permet de donner un nom à votre service. Par exemple : 
```yaml
      name: my_dnsmasq_server
```

* `type`
      désigne le nom d'un module service. Pour le moment il n'existe que le module dnsmasq. Par exemple :
```yaml
      type: dnsmasq
```
* `config`
      Votre service aura probablement besoin de fichiers de configuration. À vous de les fournir selon votre besoin puis d'indiquer leurs emplacements via ce paramètre. La syntaxe est la suivante :
```yaml
      config: <src>!<dest>
```

Maintenant que votre service est spécifié vous devez encore paramétrer ses différentes connexions avec votre réseau yane. Yane permet de relier vos machines à votre service uniquement via un bridge. Cela vous oblige à fournir au moins un bridge pour vos services.

**Informations complémentaires**

Quel que soit le service ajouté à votre réseau celui-ci agira comme une passerelle sur les hôtes relié à votre serveur. Celui-ci sera alors directement relié à votre machine et donc potentiellement à internet. Cette fonctionnalité va donc altérer vos paramètres `nat`.

**Important :** Vous devez fournir une adresse IP au service si vous voulez que celui fonctionne :
```yaml
bridges:
  interfaces: dhcpserver:v0:192.168.5.1/24! ...
```

### Exemple de syntaxe
``` yaml
services:
  -
    name: dhcpserver
    type: dnsmasq
    config: ./dnsmasq.conf!/etc/dnsmasq.conf

bridges:
  -
    name: br-int
    interfaces: m1:eth1!m2:eth1!m3:eth1!m4:eth1!r1:eth4!dhcpserver:v0:192.168.5.1/24
```