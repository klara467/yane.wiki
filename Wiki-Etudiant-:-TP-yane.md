# TP Yane

** Objectifs :** Apprendre à manipuler l'outil Yane en créant un réseau complet et en maîtrisant sa manipulation.

Rappel : switch=bridges dans yane

## 1 - Création du réseau

Montez le réseau suivant sous yane : 

On aura besoin de créer 2 sections principales dans notre fichier yane.yml : 
* Une section `hosts` ( on pourra laisser le mode par défaut netns )
* Une section `bridges`

On pourra rajouter une section `consoles` et une section `dumpif` si on veut afficher les consoles de chaque ou certains hôtes et/ou si on veut garder des traces de nos échanges protocolaires entre hôtes.


## 2 - Manipulation du réseau

Lancez la simulation

On peut lancer wireshark pour observer le trafic des interfaces si on le désire

Sur la console de `host-a` , envoyer un ping à `host-b` pour vérifier que le réseau 1 fonctionne.

Faites de même depuis `host-e` à `host-f` pour vérifier le réseau 2

Et encore avec le réseau 3 

Puis on envoie un ping de `host-a` à `host-c` et host-e pour vérifier que les `switchs` fonctionnent. 

On devrait voir apparaître la requête dans les hôtes qui la reçoivent. Si on ne voit pas apparaître la requête , c’est qu’il y a un problème de configuration dans notre réseau.

On peut arrêter la simulation . 