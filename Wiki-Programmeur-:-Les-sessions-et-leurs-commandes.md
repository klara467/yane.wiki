Une session est une instance de yane. Cela signifie qu'un réseau peut être émulé plusieurs fois en même temps. 

Chaque session est représentée par un identifiant unique. Cet identifiant permet de différencier des hôtes qui auraient le même nom mais qui ne seraient pas dans la même session. Grâce aux sessions vous pouvez travailler sur deux réseaux identiques mais y simuler deux utilisations différentes. Les sessions ont pour but de pouvoir confronter des modèles ou simplement de pouvoir paralléliser vos expériences.

La ligne de commande de yane a plusieurs objectifs qui sont : lancer une session, stopper une session, lister les sessions, et enfin donner accès aux consoles et/ou terminaux d'une session. 
## Comment utiliser les sessions ?
**Remarques :**
* Pour obtenir une aide concise vous pouvez utiliser l’option `-h` :
 ``` 
$ yane -h
```
Vous obtiendrez un message avec, notamment, la version de yane, les modules chargés, les options possibles et leurs syntaxes.
* Yane doit impérativement être lancé avec les droits « root ».

## Syntaxe 
Il existe plein d’options permettant une utilisation plus pertinente et approfondie de yane :
```
$ yane [-f <cfg>] [-s <id>] [-c] [-v] [-w] [-k]  [-l]
```

`cfg` : fichier de configuration

`id` : id / numéro de sessions

### Lancer une session

En supposant que votre répertoire courant possède un fichier yane.yml, vous pouvez lancer une session avec :
```
$ yane
```

Il est aussi possible, mais conseillé seulement lorsqu’on sait bien réaliser des fichiers de configurations, de pouvoir lancer une session sur un fichier personnel avec :

```
$ yane -f <FILE_NAME>
```

Supposons le réseau suivant : yane.yml. Lorsque que l'on lance yane avec la commande `$ yane`, l'identifiant de session sera choisi par yane. Ce choix n'est pas aléatoire. C'est en réalité le Pid du processus résultant de la commande `$ yane`. Cela impose par défaut l'unicité de l'identifiant.

Cependant pour diverses raisons (esthétiques, pratiques) vous pourriez avoir besoin de définir l'identifiant vous même. Cela est réalisable grâce à l'option `-s`. 

**Par exemple :** 
`$ yane -s 1234` 
va créer une session avec 1234 comme identifiant. Attention vous devez fournir un identifiant unique !

L'option -s devrait toujours être présente si vous manipulez plusieurs sessions en parallèle. 
Elle permet de lancer la session avec l’ID spécifié.
Ainsi utiliser 10 fois de suite la simple commande `$ yane` lancera 10 sessions du même réseau.

Nous souhaitons maintenant avoir accès à la console `host-a` de la session 1234. 
L'option `-c <HOST_NAME>` permet l'ouverture d'une console sur un hôte. 

Il nous suffit alors de la combiner avec l'option `-s <SESSION_ID>` :  `$ yane -s 1234 -c host-a` .


Le terminal peut être mis sur une fenêtre sur un hôte avec :

```
$ yane -s <SESSION_ID> -w
```

On peut aussi avoir intérêt à vouloir connaître les logs lors du lancement de yane, ils sont disponibles grâce à l’option :

```
$ yane -v
```
### Lister les sessions

Pour obtenir tous les id/numéros sessions en cours d’utilisation :
```
yane -l 
```

### Arrêter une session

Pour stopper la seule session en cours :
```
$ yane -k
```

Pour stopper une session à partir de son ID :
```
$ yane -s <SESSION_ID> -k
```

Comme lors du lancement d’une session, on peut désirer voir les logs lors de l’arrêt de la session. On peut les afficher lors de l'arrêt avec :
```
$ yane -v -k 
$ yane -v -s <SESSION_ID> -k
```

### Attacher un hôte

On suppose qu'il existe une unique session. Pour attacher un hôte au terminal courant :
```
$ yane -c <HOST_NAME>
```
Dans le cas ou il y a plusieurs sessions :
``` 
$ yane -s <SESSION-ID> -c <HOST_NAME> 
```
## Fonctionnement des sessions
***

L'identifiant de session est stocké dans la variable `SESSION_ID` . Cette variable est globale. Elle est donc accessible dans tous les modules, toutes les fonctions de yane. Cette variable est définie dans le fichier yane


## Exemple concret de création d’une session :