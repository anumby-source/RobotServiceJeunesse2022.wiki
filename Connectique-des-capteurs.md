8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio] (https://github.com/arnaudrco/visio/wiki) contacts et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

Site Anumby [ici](https://www.anumby.org/micropython-sur-esp/) Environnement IA [ici](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python) TP sur esp [ici](https://github.com/arnaudrco/CROUS-micro-python/wiki) TP sur Raspberry PICO [ici](https://github.com/anumby-source/raspberry-pico/wiki) cours micro python de Chris [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/microPython-2.pptx)

1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Electronique du kit 2021](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit ultrason avec led multicolore](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
***

# les connecteurs

Le logiciel auto test des capteurs est [ici](https://github.com/anumby-source/RobotServiceJeunesse2022/tree/main/code/auto-test-multicouleur)

connecteur 2x4 avec un détrompeur sur la deuxième ligne

Pour connecter

vertical en vert : capteur ultrason

horizontal orange pour solaire

![detrompeur](https://github.com/anumby-source/developpement-voiture/blob/main/detrompeur.png)

Avec des connecteurs de récupération et un pistolet à colle on peut tout réaliser soi-même :

![connecteur](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/connecteur.png)

# capteur ultrason 

Le capteur ultrason est connecté à D5 (fil vert) et D6 (fil jaune), GND (fil noir) et 3V (fil rouge). Si l'alimentation est sur prise USB, le capteur peut venir se brancher sur VCC

![sr04](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason/sr04.png)

# capteur ultrason avec LED multicolore

Le capteur ultrason va allumer une led multicolore

- Rouge si distance < 10 cm
- Verte  si distance > 40 cm
- la couleur va changer du jaune, blanc au bleu pour les positions intermédiaires

![neo-robot](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/D%C3%A9tecteur%20de%20collisions/neo-robot.png)

Pour le montage, la PIN D-IN de la LED est placée sur l'entrée TRIGGER du capteur ultrason

![neo](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/D%C3%A9tecteur%20de%20collisions/neo.png)

le brochage ws2811

![ws2811](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/D%C3%A9tecteur%20de%20collisions/ws2811.png)

amusez-vous à faire le montage avec le [code](https://github.com/anumby-source/RobotServiceJeunesse2022/tree/main/D%C3%A9tecteur%20de%20collisions/neo)

# une balance solaire

Pour la voiture guidée par le soleil, nous réalisons un pont diviseur avec 2 résistances R1 et R2

![pont](https://github.com/arnaudrco/exemples/blob/main/pont.png)

Avec 2 résistances égales R1 = R2, la sortie de tension est VOUT = VIN / 2

Nous relions les 2 cellules solaires en sens inverse l'une de l'autre pour faire une balance de tension : le + de l'une avec le - de l'autre. C'est étrange ? 

![inverseur](https://github.com/arnaudrco/exemples/blob/main/inverseur.png)

C'est amusant : nous avons une tension qui est positive ou négative si une cellule est plus éclairée que l'autre. Il ne reste plus qu'a relier la balance sur l'entrée analogique d'un côté et de l'autre sur notre diviseur de tension

![solaire](https://github.com/anumby-source/developpement-voiture/blob/main/solaire.png)

Voilà, notre capteur solaire est monté ! Il ne reste plus qu'à le positionner sur le bouchon vers l'avant ou en bas. Bonne route !

# références et codes

Code pour réaliser une voiture multicouleur [ICI](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/auto-test-multicouleur.ino)

Suite dans [électronique-de-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)