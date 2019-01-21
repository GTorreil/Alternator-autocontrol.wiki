Alternator-autocontrol propose 3 moyens de piloter l'induit de votre alternateur-moteur : 
- Direct PWM
- Digital Pot
- Brushed ESC

Chacun a ses avantages et inconvenants détaillés ci dessous. 

### Direct PWM 〰️ 
La méthode Direct PWM consiste à piloter l'induit par commutation générée par l'Arduino lui-même. Cela se fait au travers d'un simple transistor et de quelques composants passifs. 
- **Avantages :** C'est le plus simple. C'est aussi la solution la plus compacte. 
- **Inconveignants :** La fréquence de communtation est lente (~60Hz). Cela peut être bruyant. 
- **Résolution de contrôle :** 256 points

### Digital Pot (en développement -- j'attends toujours mes digital pots par la poste.. 📦 )
La méthode Digital Pot utilise un potentiomètre numérique pour commander une carte de contrôle DC. 
- **Avantages :** Haute fréquence de découpage, robuste (pilotage séparé), modulaire. 
- **Inconveignants :** Moins résolu que les autres méthodes. Pilotage plus complexe. 
- **Résolution de contrôle :** 100 points


### Brushed ESC (! Non testé !) 🛩 
La méthode Brushed ESC permet d'utiliser un esc pour moteur DC (brushed). 
- **Avantages :** Comme le Digital Pot, mais plus simple à brancher. 
- **Inconveignants :** Susceptible de poser des problèmes de comm (calibration de l'entrée...), fréquence de découpage inconnue. 
- **Résolution de contrôle :** 180 points

*La fonctionnalité a bien été écrite dans le firmware, mais je ne l'ai pas testée! (pas d'esc brushed)

Si vous avez testé cette méthode faites le moi savoir! On pourra compléter cette page.*