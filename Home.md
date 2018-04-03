Bienvenue sur le Wiki de Alternator-autocontrol!

Ce wiki vous présentera (tant bien que mal) ce qui est fait ici et comment vous pouvez faire la même chose ! 

## Qu'est-ce qui est fait ici ? 
### Le projet
Ce projet fait suite à une innovation publiée par Chang sur le forum Cyclurba [ici](http://cyclurba.fr/forum/407887/motoriser-vn-lo-alternateur-voiture.html?discussionID=17333#msg407887). 
Chang a converti un alternateur de voiture en moteur électrique pour vélo. C'est une idée qui permet de s'équiper pour très peu d'argent d'un moteur puissant et résistant ! 

Pour utiliser l'alternateur comme moteur, Chang alimente l'induit de celui-ci en continu à une tension d'environ 12V. Cela offre un bon rapport couple/vitesse, mais sûrement pas optimal. 

Ce projet vise à fabriquer une unité de contrôle de l'induit capable de modifier dynamiquement sa tension en fonction du régime et d'autres conditions. De cette façon, on peut optimiser la vitesse, le couple, et l'efficacité énergétique de l'alternateur-moteur à tout moment ! 

### Le matériel
L'unité de contrôle en cours de mise au point utilise l'Arduino Pro Mini comme processeur central. Des fonctionnalités annexes y sont rattachées. 

### Le logiciel 
Le logiciel (firmware) est développé en Arduino. Il vise à être modulable : en éditant le fichier de configuration vous pouvez l'adapter à votre véhicule facilement. 

## Réaliser votre système d'auto pilotage d'induit 
Il est un peu tôt dans le développement de ce projet pour vous proposer de le faire. Mais vous pouvez vous y aventurer et participer au développement ! 

### choix techniques : 
Vous devez faire certains choix techniques : 
- Choisir un [moyen de contrôle de l'induit](https://github.com/GTorreil/Alternator-autocontrol/wiki/Moyens-de-contrôle-de-l'induit)