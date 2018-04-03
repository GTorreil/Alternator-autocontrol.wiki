Alternator-autocontrol propose 3 moyens de piloter l'induit de votre alternateur-moteur : 
- Direct PWM
- Digital Pot
- Brushed ESC
Chacun a ses avantages et inconvenants détaillés ci dessous. 

### Direct PWM
La méthode Direct PWM consiste à piloter l'induit par commutation générée par l'Arduino lui-même. Cela se fait au travers d'un simple transistor et de quelques composants passifs. 
- **Avantages :** C'est le plus simple. C'est aussi la solution la plus compacte. 
- **Inconveignants : ** La fréquence de communtation est lente (~60Hz). Cela peut être bruyant. 
- **Résolution de contrôle : ** 256 points

### Digital Pot (en développement)
La méthode Digital Pot utilise un potentiomètre numérique pour commander une carte de contrôle DC. 
- **Avantages :** Haute fréquence de découpage. C'est robuste (pilotage séparé) et c'est modulaire. 
- **Inconveignants :** Un peu moins résolu que les autres méthodes. (mais toujours bien suffisant)
- **Résolution de contrôle : ** 100 points

### Brushed ESC
La méthode Brushed ESC permet d'utiliser un esc pour moteur DC (brushed). 
- **Avantages :** C'est simple à mettre en oeuvre. 
- **Inconveignants :** Peut poser quelques problèmes avec la calibration de l'entrée...