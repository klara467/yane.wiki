## Introduction

La configuration de Yane se fait au travers d'un fichier `yaml` nommé `yane-config.yml`.

Les fichiers `yaml` se basent sur le langage YAML , qui permet de représenter des données structurées de manière naturelle et moins verbeuse ( YAML = Yaml Ain’t Markup Language → YAML n’est pas un langage de balisage ) , c’est le point principal pour lequel on utilise `yaml` plutôt qu’un autre langage. La lecture de ces fichiers est donc très facile et ne demande presque aucune connaissance en développement. Ce qui peut encourager l’utilisation de ce langage est le fait qu’il permet la prise en charge d’importants types de données : les tableaux, les dictionnaires , les listes, les cas, ainsi que les langages les plus populaires ( python, javascript, java , etc.. )

Mais ici, nous allons voir comment bien structurer ses fichiers `yaml` , afin de pouvoir réaliser une configuration poussée de Yane.

## 1 - Les bases de YAML

***

### Listes et dictionnaires 


Tout d’abord, il faut savoir que presque chaque fichier `yaml` commence avec une liste. Cette liste est construite avec des paires ( ou items ) écrites de cette manière :  `clé: valeur` . Ces paires sont appelées des dictionnaires. 

Aussi, tous les fichiers `yaml` commencent avec `---` et se terminent avec `…` , c’est une convention de nommage qui indique le début et la fin d’un document.

Les listes se forment de cette manière : ( chaque membre d’une même liste doivent commencer avec la même indentation ) 

 ```
---
# Une liste de mots
- cactus
- chat
- pigeon
…
```

On peut voir que chaque membre de la liste commence avec `- `  . 

**Attention :** Les espaces dans YAML sont TRES importants ! Si on les oublie, le fichier ne comprendra pas la syntaxe .


Pour écrire les dictionnaires , comme dit au-dessu, on utilisera la syntaxe `clé : valeur`. Les valeurs dans les dictionnaires sont scalaires. Elles agissent comme un même type scalaire en  langage python ou javascript : il suffit de mettre les strings entre guillemets et de laisser les numéros sans guillemets, et l’analyseur comprendra tout seul ! 

### Exemple 

```
---
cactus: plante
chat: animal
pigeon: animal
...
```

Il est possible de faire des listes de dictionnaires, de dictionnaires avec des membres en liste, ou tout ce que l’on veut.

```
---
animal:
	- carnivore:
		- chat
		- lion
	- granivore:
		- pigeon
		- perroquet
…
```

Ces listes et dictionnaires peuvent être aussi représentés de cette manière, appelées alors des `Flux collections` :

```
---
carnivore: {vivant: chat, éteint: t-rex}
#une liste de mots
[‘carnivore’, ‘herbivore’, ‘granivore’]
...
```

Mais il n’y a pas d’indication de préférence de syntaxe avec yane, juste n’oubliez pas les espaces !


### Booleans

YAML prend en compte les valeurs booléennes sous différentes formes :

```
creer_valeur: yes
supprimer_valeur: no
ajouter_valeur: True
deplacer_valeur: TRUE
instancier_valeur: false
…
``` 


Mais si on veut avoir nos valeurs compatibles avec les règles yamllint par défaut, il faut utiliser `true` ou `false` en minuscule.  
Yamllint est un fichier permettant de rechercher les problèmes / erreur de syntaxe dans les fichiers source à partir de règles par défaut. On peut modifier ce fichier en activant, désactivant ou modifiant certaines règles , pour permettre à notre fichier `yaml`d’être écrit comme on le souhaite.
On peut donc utiliser les formes décrites au-dessus, mais il faudra les activer dans le fichier yamllint.

### Strings 

Les strings YAML sont en format Unicode, on n’a pas besoin de mettre les guillemets.

Ces chaînes peuvent s’étendre sur plusieurs lignes avec `|` ou `>`  ( comme le `\` sous linux ) : 

```
---
exemple: |
	voici comment utiliser
	les lignes
	étendues
…
```


### Les nombres


Pour ce qui est des nombres, YAML reconnaît presque tout types numériques ( des exponentiels, des virgules, un infini positif `.inf` ou négatif `-.Inf` , etc .. ) . Un integer pourra être écrit en décimal, hexadécimal ou en octal :
```
---
integer: 245
hexa: 0x31d4
octal: 011231
…
```

Une valeur hexadécimale sera reconnue avec un 0x au début, alors qu’il valeur octale aura juste besoin de commencer par un 0 .



Nous sommes maintenant prêt pour pouvoir écrire nos fichiers `yaml` sans problèmes ! Il nous faut maintenant voir comment yane utilise ces fichiers.

## 2 – Utilisation avec yane

***

**Rappel :** Le parser yaml utilisé dans yane est très primitif, il ne tolère aucune subtilité. Il est donc important de respecter scrupuleusement la syntaxe.

Le fichier de configuration contient par exemple les lignes suivantes:

```
—--			
yane :		
  verbose: True
#Rappel :l’imbrication permet de mapper un scalaire aux listes, ici yane avec  verbose
hosts :
  default :
    -
      mode: netns
netns :
  default:
    -
      files: %n/etc:/    
docker :
  default:
    -
      image: "alpine:latest"
      files: docker/%n:/
```

Il existe aussi les symboles d’ancrage `&`et `*` , qui font appel à l’ancre pour réduire la duplication ( l’éviter si possible ).
Avant d'observer les différentes sections, détaillons les macros qui peuvent être utilisées

### Les macro

Les macros suivantes sont définies
* `%n` est remplacé par le nom de l'hôte en cours de définition ;
* `%m` est remplacé par le mode de l'hôte en cours de définition (ntensou docker) ;
* `%N` est remplacé par le nom du réseau en cours de définition ;
* `%v` est remplacé par la version du réseau en cours de définition.

Chaque macro peut être utilisée dans le nom d'une variable. Les variables sont initialisées dans un certain ordre, et les substitutions ne peuvent se faire que si elles respectent cet ordre. Par exemple le nom est analysé avant le mode, donc le nom ne peut pas être défini avec la macro %m.

### La section yane

Cette section permet de configurer le simulateur lui-même. Elle peut contenir les éléments suivants.
* `verbose` qui peut prendre les valeurs True ou False


### La section hosts
Cette section permet de décrire la configuration d'un hôte, quel que soit son mode. Les paramètres suivants sont disponibles
* `mode` définit le mode de simulation par défaut. Elle peut prendre les valeurs netns ou docker.

### La section netns
C'est le paramétrage des hôtes de type netns, elle peut contenir les éléments suivants
* `files` définit les fichiers à recopier dans un hôte avant son boot.

### La section docker
Pour paramétrer les hôtes de type docker, les options suivantes sont disponibles 
* `image` définit le nom de l'image par défaut.


Vous pouvez trouver plus d’exemple de sections ainsi que des explications poussées sur l’utilisation des fichiers yaml [ici](https://yaml.org/spec/1.2/spec.html) .
