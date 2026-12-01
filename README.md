Mon projet est un jeu en 2D : https://anike1234.github.io/jeu2d/
L'IA(Gémini) a été utilisée pour le calcule des mouvements ainsi que l'analayse des fréquences audios

Documentation générée en partie par Gémini :
#  Jeu 2D Rythmé

Un jeu de tir en 2D entièrement basé sur le rythme et l'analyse de fréquences d'un fichier audio (MP3). Les ennemis apparaissent en temps réel selon les instruments de la musique (basses, voix, aigus) !

##  Fonctionnalités
- **Analyse Audio en Direct** : Utilisation de l'API Web Audio pour analyser les fréquences de la chanson et faire spawner des ennemis rythmés.(fréquences et intervalles générées par de l'IA :Gémini)
- **Multisupport** : Jouable à la souris (PC) et entièrement tactile (smartphones et tablettes).
- **Personnalisation** : Réglage du nombre maximum d'ennemis et de leur vitesse avant de commencer.
- **Gestion de Partie** : Écran de menu, bouton pause, condition de défaite (le joueur grandit si les ennemis le touchent) et condition de victoire (fin de la chanson).

---

##  Technologies utilisées
- **HTML** pour le rendu graphique 2D.
- **JavaScript ** pour la logique du jeu et la gestion orientée objet (Classes `Player`, `Projectile`, `Enemy`).
- **Web Audio API (`AnalyserNode`)** pour l'analyse spectrale du son.
- **CSS3** pour l'interface du menu.

---

##  Comment jouer
1. Ouvre la page principale du jeu dans ton navigateur.
2. Choisis ou glisse-dépose un fichier **MP3** depuis ton appareil.
3. Ajuste les paramètres de difficulté si besoin (nombre d'ennemis et vitesse).
4. Clique sur **Démarrer**.
5. Touche ou clique n'importe où sur l'écran pour tirer des projectiles vers l'endroit touché et détruire les ennemis en rythme !