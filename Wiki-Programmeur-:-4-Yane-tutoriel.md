## Un réseau simple

***

Dans ce tutoriel nous allons émuler le réseau composé de 2 hôtes (A et B) reliés par un simple lien.

Vous pouvez trouver le fichier `yane.yml` dans le répertoire `examples/tuto-1`

## Créer le réseau
***

Pour spécifier notre réseau à yane, nous utilisons YAML. Créons le fichier yane.yml dans lequel nous saisissons les lignes suivantes :

```yaml
network:
  name: basic
  version: 1.0
  hosts:
    - host-a
    - host-b
```

Expliquons un peu ! Tout d'abord le réseau doit avoir un nom et une version. Ensuite nous définissons nos hôtes par un `name` et un `mode` grâce à la balise `hosts`. Vous pouvez spécifier autant d'hôtes que vous le voulez. La technique de virtualisation utilisée pour ces hôtes est netns (plus précisément, c'est celle configurée par défaut). Nous allons voir comment la changer.

**Attention :** le YAML n'utilise aucunes tabulations pour l'indentation, veillez à utiliser des espaces.

## Créer des liens

***

Un lien est spécifié par de la façon suivante :`if1!if2`. Cela signifie qu'un lien relie deux interfaces (`ifx`). Les interfaces sont de la forme : `h:i[:a]`. h correspond au nom du premier hôte, i au nom de l'interface de cet hôte. Enfin on peut ajouter à chaque interface une adresse IPv4 a. On peut alors ajouter à notre fichier les deux lignes suivantes :
```yaml
links:
  - host-a:v0:192.168.1.1/24!host-b:v0:192.168.1.2/24
```

## Lancer la simulation

***

Afin d'interagir avec notre réseau. On peut afficher les consoles de chaque hôte en ajoutant ces lignes à yane.yml :
```yaml
consoles:
  - all
```

Si l'on souhaite seulement certaines consoles il suffit de les spécifier de la façon suivante :
```yaml
consoles:
  - host-A host-B
```

Enfin on peut lancer la simulation :
```$ yane```

Si on préfère on peut utiliser le mode `verbose` qui affiche plus de description (yane affiche les messages LOG):

```$ yane -v```

## Tester notre simulation

***

Basculez sur la console de `host-a`. Nous allons essayer d'écouter notre interface :

```$ tcpdump```

Sur la console de `host-b`. Essayez d'envoyer des données à `host-a`, on peut, par exemple, faire un ping : 

```$ ping -c 1 192.168.1.1```

Si tout s'est déroulé comme prévu vous devriez obtenir sur `host-a` :

```17:19:23.300866 IP 192.168.1.1 > r2d2: ICMP echo request, id 8751, seq 1, length 64
17:19:23.300887 IP r2d2 > 192.168.1.1: ICMP echo reply, id 8751, seq 1, length 64
```

Maintenant nous aimerions pouvoir garder traces de tous les échanges protocolaires qui se sont déroulés entre nos hôtes. Pour cela yane peut "sniffer" chaque interfaces. Pour "sniffer" toutes les interfaces de notre réseau :
```yaml
dumpif:
  - all
```

Si vous relancez la simulation vous allez voir cette ligne apparaître :
```
wireshark -i /tmp/nssi/16977/host-a/v0 -i /tmp/nssi/16977/host-b/v0 `
```

Ce qui signifie que vous pouvez lancer wireshark pour observer le trafic de vos interfaces.

## Stopper la simulation

***

On peut arrêter la simulation en tapant (uniquement s'il n'y qu'une seule session) : 
```$ yane -k```

Sinon il faut récupérer l'ID de la session que l'on désire stopper : 
`$ yane -l puis `$ yane -s <ID> -k`

## Changer d'outil de simulation

***

Imaginons que vous soyez un peu exigeant·e et que vous souhaitiez utiliser un autre outil de virtualisation que les `netns`. Comment pouvez-vous faire ? C'est très simple, il vous suffit de changer le mode de l'hôte concerné.
À titre d'exemple, modifions le fichier yane.yml de la façon suivante
```yaml
network:
  name: basic
  version: 1.0
  hosts:
    - host-a
      mode: docker
    - host-b
      mode: docker
```

Si nous lançons à nouveau une simulation, nous constatons que c'est bien docker qui est utilisé et non plus les netns.


## Utiliser un switch Ethernet

***

Pour relier entre elles plus de deux machine, yane permet d'utiliser des switch Ethernet. Ils sont nommés `bridge`, du nom de l'outil Linux utilisé pour les mettre en place.
Nous allons ici créer le réseau de la figure suivante.

![](https://github.com/klara467/yane/blob/master/examples/bridge-1/bridge-1.png)

Le fichier de description de ce réseau est le suivant. Vous pourrez le trouver dans le répertoire `examples/bridge-1`

```yaml
network :
  name: bridge-1
  version: 1.0
  hosts:
    - host-a
    - host-b
    - host-c

  bridges :
    - jeff
      interfaces: host-a:v0:192.168.1.1/24!host-b:v0:192.168.1.2/24!host-c:v0:192.168.1.3/24

  consoles :
    - all

  dumpif :
    - all
```

Les switch Ethernet sont donc définis dans une section bridges. Chaque bridge est caractérisé par un nom.
La liste des équipements reliés à ses interfaces peut également être donnée, comme dans cet exemple, sous la forme `if0!if1!...!ifn` où chaque ifk est de la forme `h:i:a` où h est un hôte (défini par ailleurs) i est une interface sur h et a est l'adresse IPv4 à configurer sur l'interface i de h.
Si l'on souhaite choisir les noms des interfaces du bridge, alors il ne faut pas utiliser l'option interfaces (qui choisit automatiquement les noms) mais les définir dans une section links.
