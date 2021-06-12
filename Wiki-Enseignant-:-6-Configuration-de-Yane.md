## Introduction 

***

La configuration de yane se fait au travers d'un fichier yaml nommé yane-config.yml.

Les fichiers yaml se basent sur le langage YAML , qui permet de représenter des données structurées de manière naturelle et moins verbeuse ( YAML = Yaml Ain’t Markup Language → YAML n’est pas un langage de balisage ) , c’est le point principal pour lequel on utilise yaml plutôt qu’un autre langage. La lecture de ces fichiers est donc très facile et ne demande presque aucune connaissance en développement. Ce qui peut encourager l’utilisation de ce langage est le fait qu’il permet la prise en charge d’importants types de données : les tableaux, les dictionnaires , les listes, les cas, ainsi que les langages les plus populaires ( python, javascript, java , etc.. )

Attention, le parser yaml utilisé dans yane est très primitif, il ne tolère aucune subtilité. Il est donc important de respecter scrupuleusement la syntaxe.
La syntaxe de mappage est de cette manière ; clé: valeur
( l’espace entre le : et valeur est très important ! )

Le fichier de configuration contient par exemple les lignes suivantes:
```
—			( permet de définir l’utilisation de la syntaxe YAML )
yane :			( l’imbrication permet de mapper un scalaire aux listes, ici yane avec  			 verbose )	
  verbose: True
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

Il existe aussi les symboles d’ancrage « & » et « * » , qui font référence à l’ancre pour réduire la duplication ( l’éviter si possible ).
Avant d'observer les différentes sections, détaillons les macros qui peuvent être utilisées

## Les macros 

***

Les macros suivantes sont définies : 
* %n est remplacé par le nom de l'hôte en cours de définition ;
* %m est remplacé par le mode de l'hôte en cours de définition (ntensou docker) ;
* %N est remplacé par le nom du réseau en cours de définition ;
* %v est remplacé par la version du réseau en cours de définition.

Chaque macro peut être utilisée dans le nom d'une variable. Les variables sont initialisées dans un certain ordre, et les substitutions ne peuvent se faire que si elles respectent cet ordre. Par exemple le nom est analysé avant le mode, donc le nom ne peut pas être défini avec la macro %m.

## La section yane 

***

Cette section permet de configurer le simulateur lui-même. Elle peut contenir les éléments suivants : 
* `verbose` qui peut prendre les valeurs `True`ou `False`

## La section hosts
***

Cette section permet de décrire la configuration d'un hôte, quel que soit son mode. Les paramètres suivants sont disponibles : 
* `mode` définit le mode de simulation par défaut. Elle peut prendre les valeurs `netns` ou `docker`.


## La section netns 
***
C'est le paramétrage des hôtes de type netns, elle peut contenir les éléments suivants : 

* `files` définit les fichiers à recopier dans un hôte avant son boot.

## La section docker 


***

Pour paramétrer les hôtes de type docker, les options suivantes sont disponibles : 
* `image` définit le nom de l'image par défaut.

Vous pouvez trouver plus d’exemple de sections ainsi que des explications poussées sur l’utilisation des fichiers yaml [ici](https://yaml.org/spec/1.2/spec.html)
