Bienvenue sur le Wiki de Alternator-autocontrol!

## Introduction 
### Le projet
Ce projet fait suite à une idée publiée par Chang sur le forum Cyclurba [ici](http://cyclurba.fr/forum/407887/motoriser-vn-lo-alternateur-voiture.html?discussionID=17333#msg407887). 
Cela consiste à convertir un alternateur de voiture en moteur électrique pour vélo et permet de s'équiper pour très peu d'argent d'un moteur puissant et résistant ! 

Pour utiliser l'alternateur comme moteur, Chang alimente l'induit de celui-ci avec une tension continue d'environ 12V. Cela offre un bon rapport couple/vitesse, mais certainement pas optimal. 
Le courant d'appel sous 12V, l'intensité du champ magnétique, le rapport kV du moteur et d'autres paramètres évoluent d'un alternateur à l'autre. 

Ce projet vise à concevoir une unité de contrôle de l'induit capable de modifier dynamiquement sa tension (donc son courant) en fonction du régime, de la charge et d'autres conditions. De cette façon, on compte optimiser la vitesse max, le couple de reprise, le couple à vitesse nulle, la consommation de l'induit et celle du moteur.  

### Matériel
L'unité de contrôle en cours de mise au point utilise l'Arduino Pro Mini comme processeur central. Des fonctionnalités annexes y sont rattachées. 
Il est possible que le matériel évolue vers un processeur STM32 par la suite pour profiter d'une gestion des tables accélérée. 
La compatibilité avec le STM32F103C8T6 est actuellement surveillée mais pas implémentée. 

### Logiciel 
Le logiciel (firmware) est développé en Arduino. 
Il fait autant que possible possible abstraction des allocations dynamiques de mémoire pour être le plus fiable possible. 
Le logiciel fait de la recherche rapide dans une cartographie qui donne l'intensité à envoyer dans l'induit en fonction du régime et de la charge. 

## Réaliser votre système d'auto pilotage d'induit 
Il est un peu tôt dans le développement de ce projet pour vous proposer de le faire. Mais vous pouvez vous y aventurer et participer au développement ! 

### choix techniques : 
Vous devez faire certains choix techniques : 
- Choisir un [moyen de contrôle de l'induit](https://github.com/GTorreil/Alternator-autocontrol/wiki/Moyens-de-contrôle-de-l'induit) et le configurer
- Choisir un moyen de mesure de vitesse
- Choisir un moyen de mesure de la charge