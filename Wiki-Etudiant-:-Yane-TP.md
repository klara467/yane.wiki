# TP – Yane



**Objectifs :** L’objectif est d’apprendre à manipuler l’outil Yane en créant un réseau complexe et en maîtrisant sa manipulation.


**Rappel :** switch = bridges dans Yane

## 1. Création du réseau

Montez le réseau suivant sous Yane :
![schéma réseau](https://github.com/klara467/yane/blob/master/examples/tp-1/image%20reseau.PNG)


Sur notre réseau nous pouvons observer 3 équipements distincts : 

* 3 switchs 
* 6 hôtes 
* 1 routeur (st7)

Chaque switch des trois réseaux sont reliés au routeur principal, qui permet de relier tous les réseaux entre eux.

Chaque switch de chaque réseau possède deux hôtes, reliés tous deux au switch.

Il y a trois réseaux distincts : `192.168.1.0`, `192.168.2.0` et `192.168.3.0` .  


Nous allons alors besoin de créer ces équipements dans notre fichier yane.yml .
Pour ce faire nous devrons ajouter les sections suivantes :

* la section `hosts`
* la section `bridges` ( pour les switchs )
* la section `links` ( pour le routeur )

On pourra rajouter une section `consoles` et une section `dumpif` si on souhaite modifier l'affichage des consoles de chaque ou certaines hôtes et/ou si on veut garder des traces de nos échanges protocolaires entre hôtes 


Nous allons donc procéder à l’élaboration de notre fichier en plusieurs étapes :

### Création des hôtes


Les hôtes `host-a` et `host-b` font partis du réseau 192.168.1.0/24 , les hôtes `host-c` et `host-d` du réseau 192.168.2.0/24 et les hôtes `host-e` et `host-f` le réseau 192.168.3.0/24. Nous pouvons les laisser en mode par défaut (netns) mais on pourra choisir de mettre les modes que l’on désire. Il est mieux de donner un `name` pour chaque hôte.

### Création des switchs

Ici, nous allons nous servir des noms donnés précédemment aux hôtes. Leurs adresses IP doivent correspondre au schéma du réseau.

Le switch numéro 1 sera relié aux hôtes ( il aura les `interfaces` ) suivants : 192.168.1.1/24 et 192.168.1.2/24 ( `host-a` et `host-b` ).

De même pour les deux autres switch avec les hôtes de leur réseau .

**Rappel :** switch 2 est dans le réseau 192.168.2.0/24 et le switch 3 le 192.168.3.0/24 .


### Création du routeur

Comme le routeur permet de relier les switchs ensemble, il sera inscrit dans la section links. Il reliera les trois switch ensemble.

### Section consoles

Si vous voulez n'ouvrir qu'une console par réseau, vous pouvez. Pas besoin d'ouvrir tous les consoles ! Ici, comme il n'y en a pas beaucoup cela ne pose pas vraiment de problème , mais si vous vous retrouvez avec 40 hôtes ce n'est pas la même histoire ! Voici la section `consoles` écrite :

```yaml
consoles :
 - 
    host : host-a
    mode : xterm
 - 
    host : host-c
    mode : xterm
 -
    host : host-e
    mode : xterm
```


## 2. Manipulation du réseau

Ici, nous allons voir comment vérifier que ce réseau fonctionne, et comment l’utiliser :

* Lancez la simulation

* On peut lancer wireshark pour observer le trafic des interfaces si on le désire.

* Sur la console de host-a , envoyer un ping à host-b pour vérifier que le switch 1 fonctionne.

* Faites de même depuis host-c à host-d pour vérifier le switch 2

* Et encore avec le réseau 3 .

* Puis on envoie un ping de host-a à host-c et host-e pour vérifier que le routeur fonctionne. 

* On devrait voir apparaître la requête dans les hôtes qui la reçoivent. Si on ne voit pas apparaître la requête , c’est qu’il y a un problème de configuration dans notre réseau.

* On peut arrêter la simulation . 