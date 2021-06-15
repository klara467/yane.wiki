## Comment fonctionne yane ?
yane est à l'heure actuelle simplement composé de quelques scripts en bash, ... Un jour on fera peut-être mieux, mais pour le moment, ça suffit !
Si on en ressent le besoin, on peut trouver dans le fichier yane les commandes et paramètres principaux , → [ici](https://github.com/klara467/yane/blob/master/yane).
### Structure générale
Lors du lancement du programme, un fichier de description du réseau à simuler est analysé. Il en résulte l'initialisation d'un certain nombre de variables internes, comme le nom des sessions, le mode des sessions, etc .. , ainsi que les variables de chaque modules ( consoles, services ) . Aucune commande externe n'est utilisée à ce moment.
Selon les options utilisées, les commandes nécessaires sont ensuite lancées. Ainsi, le comportement par défaut est de démarrer une instance du réseau, les commandes de démarrage des outils de virtualisation sont alors utilisées.
### Les modules
Oui, yane est modulaire ! Lors du lancement du programme, la fonction `yaneLoadModules` charge l'ensemble des modules disponibles.
Cette fonction se déroule de cette manière :
* Un parser va lire le fichier de configuration que l’on utilisera ( yane_config.yml par défaut ! )
* Il va ensuite le charger pour permettre à yane de crréer le réseau

Chaque module toto est matérialisé par un fichier` yane_module_toto` dans le répertoire pointé par `YANE_ROOT_DIR`.
Par défaut, au démarrage, yane donne la liste des modules chargés.
### Notion de session
Une session, c'est une instance d'un réseau en cours d'exécution. Pour un réseau donné (décrit par un fichier de configuration), zéro, une ou plusieurs instances peuvent s'exécuter simultanément.
yane permet, à un instant donné, d'agir sur une session unique. Elle est définie par le contenu de la variable `SESSION_ID` . Cette variable est initialisée automatiquement par yane ou peut être spécifiée par l'option `-s <id> ` si besoin.
La liste des sessions est fournie par l'option` -l`.

Vous pouvez en apprendre plus sur les session et leur commandes [ici](https://github.com/klara467/yane/wiki/Wiki-Programmeur-:-Les-sessions-et-leurs-commandes) .
### Nommage des éléments
Si une machine est décrite dans un fichier de configuration avec le nom toto, alors lors de la création de la session `sid` l'instance correspondante sera créée avec le nom `sid_toto`.
## Ajout d'un outil de virtualisation
***
Un des objectifs de yane est d'intégrer des outils de virtualisation divers et variés. Cette section décrit la structure actuelle de yane de ce point de vue.
Un outil de virtualisation est défini par le biais d'un module, tel que décrit ci-dessus. Il doit implanter un certain nombre de fonctions, listées ci-dessous en prenant comme base le nom de module `toto`. Les fonctions suivantes doivent donc être implantées en bash dans le fichier `$YANE_ROOT_DIR/yane_module_toto`
Pour mémoire, toutes les opérations décrites ici se font sur une instance d'une machine. Dans la description d'un réseau, les machines sont décrites par un nom (`host-a, host-b `par exemple). Lors de la création d'une session (l'exécution d'une simulation), ce nom est préfixé par l'identifiant de la session, de sorte à éviter les confusions. De ce fait, le `nom` décrit dans les fonctions ci-dessous sera de la forme `4832_host-a, 4832_host-b`.
### Création d'un hôte
La fonction suivante doit créer une instance de machine virtuelle.
```
createHost_toto nom
```
Si aucune initialisation n'est nécessaire avant de booter une machine, alors cette fonction est vide et ne fait rien, …
Elle permet de mettre en place le mode de la machine, et si elle en a besoin ( avec le mode docker ) elle met en place l’image choisie . L’image par défaut est l’image Alpine.
### Démarrage d'un hôte
La fonction suivante doit démarrer une instance de machine virtuelle.

```
bootHost_toto nom
```

Elle reprend les variables suivantes :
* SESSION_ID
* hostNum
* hostName
* hostMode
### Extinction d'un hôte
Cette fonction permet d’éteindre un hôte. Elle reprend les mêmes variables que `bootHost_toto`

```
shutdownHost_toto nom
```
### Destruction d'un hôte
Cette fonction permet simplement de supprimer un hôte, elle reprend aussi les mêmes variables que `bootHost_toto`, ce qui permet de « libérer » l’ID et le numéro de session de l’hôte que l’on va supprimer.
```
deleteHost_toto nom
```
### Ouverture d'un terminal
La fonction suivante doit renvoyer une chaîne de caractères contenant la commande à lancer pour obtenir un terminal sur l'hôte dont le nom est passé en paramètre.
```
yaneConsoleCmd_netns nom
```
La commande en question sera typiquement lancée dans une console (par exemple un xterm) ouverte pour cela.
##Ajout d'autres types de terminaux
**Yane est modulaire, les consoles aussi.**
En effet pour construire un nouveaux mode de console vous devez comprendre que chaque mode de console est en réalité un sous module du module `yane_module_console`.
### Nommage du module
Par conséquent le nouveau mode sera principalement codé dans le fichier `yane_module_console_modeName`.

Par exemple :
* [yane_module_consoles_tmux](https://github.com/klara467/yane/blob/master/modules/yane_module_consoles_tmux)
* [yane_module_consoles_xterm](https://github.com/klara467/yane/blob/master/modules/yane_module_consoles_xterm)
### Structure du sous-module
Chaque module doit contenir au minimum 2 fonctions :
* yaneOpenConsoleWindow_modeName
Cette fonction est appelé pour chaque terminal. Ainsi si vous souhaitez ouvrir 3 terminaux pour 3 machines différentes cette fonction sera appelée 3 fois.
Son rôle est donc d'ouvrir un terminal (xterm, gnome-terminal, konsole, terminator, ...) et d'y lancer la commande permettant d'ouvrir un shell sur la machine. Celle-ci est obtenue grâce à la fonction `yaneConsoleCmd_hostMode` des modules de virtualisations.

**Important :** Le module [yane_module_console](https://github.com/klara467/yane/blob/master/modules/yane_module_consoles)  ne doit pas être modifié car c'est lui qui appellera ces 2 fonctions.
Dans le cas de terminaux plus complexe comme tmux ou terminator qui permettent l'ouverture de plusieurs terminaux en une seule fenêtre, vous devrez probablement complexifier votre fonction. En effet vous devrez non seulement ouvrir un nouveau terminal mais aussi l'ouvrir au bon endroit. Le module [yane_module_consoles_tmux](https://github.com/klara467/yane/blob/master/modules/yane_module_consoles_tmux)en est un exemple. Si vous avez besoin de définir des variables globales vous devrez alors les déclarer dans le fichier [yane](https://github.com/klara467/yane/blob/master/yane).
Comme l'organisation des terminaux/consoles est définie dans le fichier `yane.yml` (voir [ici](https://github.com/klara467/yane/wiki) vous devrez modifier sa syntaxe si voulez ajouter des fonctionnalités. Pour cela le module [yane_module_yaml](https://github.com/klara467/yane/blob/master/modules/yane_module_yaml) devra être modifié.

* yaneKillConsoles_modeName
Cette fonction permet de supprimer les ressources spécifique de votre module. En effet la fonction `yaneKillConsoles` du module [yane_module_console](https://github.com/klara467/yane/blob/master/modules/yane_module_consoles)  kill tous les processus dont le pid est dans le fichier `.yane_${SESSION_ID}_module_consoles.pid`. C'est pourquoi je vous conseille d'écrire le plus de pids possible dans ce fichier. Pour les autres ressources, fichiers, etc. vous devrez les libérez dans cette fonction. Vous pouvez aussi choisir de ne rien faire.
## Ajout d'autres services
***
**Yane est modulaire, les services aussi.**
Un service dans yane est un module qui implémente certaines fonctions définies dans [yane_module_services](https://github.com/klara467/yane/blob/master/modules/yane_module_services). Du point de vue du réseau yane il doit être considéré comme un hôte. Cependant, contrairement à un hôte il est directement connecté à la machine hôte (votre machine) via une interface virtuelle.

**Rappel :**
La mise en place d'un host suit 2 étapes :
* Sa création : `yaneCreateHost_`
* Sa mise en service (boot) : `yaneBootHost_`
Étant donné que le service est un hôte, un peu spécial, il doit lui aussi suivre ces étapes. Pas de panique cependant ! Yane peut s'en occuper seul. En effet vous pouvez réutiliser les fonctions des modules déjà présent pour créer l'hôte.

### Comprendre par l'exemple
Imaginons que vous vouliez développer un nouveau module de service destiné à fournir une source de trafic pour votre réseau yane. Vous choisissez comme source de trafic un système Ubuntu qui envoie des e-mails à un débit que vous avez spécifié dans un fichier de configuration. Pour créer votre nouveau module vous aller devoir suivre plusieurs étapes :
### 1. Choisir un mode de virtualisation :

* `docker` (à privilégier pour les services) :
      Vous devrez fournir une image Docker avec le client mail de votre choix, plus tous les logiciels dont vous pourriez avoir besoin. Une fois l'image construite stable vous pouvez la placer dans le répertoire [YANE_ROOT_DIR/images](https://github.com/klara467/yane/tree/master/images).
* `netns` : 
      Probablement pas le plus simple car votre service sera directement lancé dans votre machine (partage une partie des mêmes fichiers) ce qui rend l'exercice potentiellement dangereux pour celle-ci.
* ...

Pour la suite on va supposer que vous avez choisi Docker.
### 2. Rédaction du nouveau module
Le nouveau module doit être nommé de cette manière : `yane_module_<MODULE_NAME>` et placé dans le répertoire [YANE_ROOT_DIR](https://github.com/klara467/yane). Ce qui pourrait donner dans notre exemple `yane_module_postfix` (à vous de trouver un nom explicite). Le nom du module doit correspondre au champ type dans le fichier `yane.yml` :
```yaml
services:
  name: postfixServer
  type: postfix
  …
```
Une fois le fichier créé celui-ci doit fournir 4 fonctions. Celles-ci seront automatiquement appelé par yane via le module [yane_module_services](https://github.com/klara467/yane/blob/master/modules/yane_module_services).
Les 4 fonctions sont :
* yaneCreateService_<TYPE>
Cette fonction doit créer le service à la manière d'un host. En effet cette fonction doit faire appel aux fonctions `yaneCreateHost_<MODE>`. Ce qui donnera dans notre exemple : `yaneCreateHost_docker`.
Créer un service à la manière d'un hôte va permettre la **création automatique des liens** entre votre réseau et le service par yane, mais aussi de boot automatiquement le service. Un autre objectif de cette fonction est de **charger les fichiers de configuration** fourni par l'utilisateur dans le service.
**Important :** Pour que yane considère votre service comme un hôte de son réseau vous devez, en plus de le créer via une fonction `yaneCreateHost_<TYPE>`, complétez les variables `hostName`, `hostMode` et `hostImage` (voir le module [yane_module_dnsmasq](https://github.com/klara467/yane/blob/master/modules/yane_service_dnsmasq)). Ici :
```
hostName[$serviceName]=$serviceName
hostMode[$serviceName]="docker"
hostImage[$serviceName]="postfix"
```
* yaneShutdownService_<TYPE>
Cette fonction sera appelée lors de l'arrêt de la session en cours. Dans cette fonction vous devrez faire appel aux fonctions `yaneShutdownHost_<MODE>`. Dans notre exemple : `yaneShutdownHost_docker`. Vous pouvez également stopper tous les processus lancés par/pour votre service.
* `yaneDeleteService_<TYPE>`
Cette fonction sera appelée lors de l'arrêt de la session en cours. Elle doit permettre de supprimer toutes les ressources lancées par votre service. Elle doit donc faire appel aux fonctions `yaneDeleteHost_<MODE>`. Dans notre exemple on fera seulement appel à `yaneDeleteHost_docker`.
* yaneRunService_<TYPE>
Cette dernière fonction est appelé juste après le boot des hôtes donc de votre service. Elle peut donc vous servir à lancer certaines applications sur votre services ou bien à le configurer. Elle est donc à compléter selon vos besoin. Dans le cas de dnsmasq par exemple c'est dans cette fonction que le module relie la machine hôte et le service puis modifie le NAT du service pour donner accès à internet au réseau yane.
### Structure des services dans yane0
Pour illustrer la structure des services dans yane rien de mieux qu'un schéma : 
### Pourquoi un service ne peut pas avoir de console au démarrage de yane ?
Les consoles sont construites à partir de la variable `console_mode`. Celle-ci est construite dans le module yaml qui n'y ajoute pas les services. Cette fonctionnalité est pourtant réalisable. Il faudrait adapter le module yaml... Dans une autre version !

***

Lors du lancement d'une simulation, un certain nombre d'opérations sont exécutées par `yane`. Il est important de comprendre l'ordre

## Lecture de la configuration

La configuration de yane (et du réseau et des hôtes) est construite en fonction des sources suivantes, lues dans cet ordre. Lorsqu'un paramètre est défini dans plusieurs sources, c'est la dernière qui l'emporte :
    • le fichier de configuration général
    • le fichier `yane.yml` du répertoire courant
    • les options de la ligne de commande.

## Analyse du contenu de chaque source

Pour chaque source, le contenu est analysé dans l'ordre suivant. Cet ordre est important, en particulier pour l'utilisation des macros dans la définition des variables.
    • la section `yane` qui décrit les paramètres principaux du simulateur ;
    • la section `network` qui décrit le réseau dans sa globalité ;
    • la section `hosts` qui liste les hôtes.
