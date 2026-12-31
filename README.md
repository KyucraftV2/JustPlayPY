# JustPlay

![Python](https://img.shields.io/badge/langage-Python-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/interface-Tkinter-informational)
![Genre](https://img.shields.io/badge/genre-combat%20tour%20par%20tour-8a2be2)
![Statut](https://img.shields.io/badge/statut-projet%20archivé-lightgrey)

*Hello, this is GitHub page for game JustPlay, a game based on fight in Dofus and Fire Emblem.*

JustPlay est un petit jeu de combat **tour par tour à deux joueurs**, écrit en Python avec Tkinter, inspiré de Dofus et de Fire Emblem. Chaque joueur choisit un nom, une couleur et une classe, puis les deux personnages s'affrontent sur une carte contenant des obstacles. Le but est de faire tomber les points de vie de l'adversaire à zéro.

> **Projet archivé** : le dépôt conserve l'historique du développement et n'est plus maintenu.

## Fonctionnalités

- Saisie en console des noms (distincts) et des couleurs (distinctes) des deux joueurs, puis choix de la classe.
- Jeu à deux sur une même fenêtre Tkinter, tour par tour ; déplacement avec les flèches du clavier, attaque avec la touche Entrée (selon `Documentations/Doc_game.txt`).
- Carte avec obstacles placés aléatoirement (`map.py`) et prise en compte des obstacles lors des attaques (une attaque bloquée par un rocher ne touche pas).
- Cinq classes, chacune avec son arme (valeurs de `def_armes_classe.py`) :

| Classe | Arme | PV de base |
|---|---|---|
| Archer | Arc | 120 |
| Archer lourd | Arbalète | 100 |
| Berserker | Hache | 90 |
| Chevalier | Épée | 100 |
| Cavalier | Lance | 110 |

- Dégâts calculés à partir de l'arme et de la résistance (« force ») de la classe adverse ; fin de partie quand un joueur n'a plus de PV.
- Pistes notées dans `Documentations/TODO.txt` (non réalisées d'après ce fichier) : animation d'attaque, journal d'attaques, potions de soin.

## Technologies

- Python 3 (les fichiers `.pyc` présents indiquent des versions 3.7 à 3.9)
- Tkinter (bibliothèque standard) et modules `random`, `time`

## Structure du dépôt

```
.
├── _class_.py             # Classes Player, ClasseJ, Arme, Game, Map
├── def_armes_classe.py    # Définition des armes et des classes
├── map.py                 # Création de la carte et des obstacles
├── jeuV2.py               # Point d'entrée : création des joueurs et boucle de jeu
├── V1_finish … V6_FINISH/ # Versions successives du projet
├── V7_/                   # Version de travail la plus récente (avec images)
├── Documentations/        # Cahier des charges, doc du jeu, TODO, versionning, crédits
└── IMPORTANT.txt
```

Les dossiers `V1` à `V7` sont des étapes du développement, décrites dans `Documentations/versionning.txt`. `IMPORTANT.txt` indique que la version à regarder est `V6_FINISH`.

## Installation et lancement

Aucun gestionnaire de dépendances n'est fourni ; seule la bibliothèque standard semble nécessaire (Python 3 avec Tkinter).

```bash
git clone https://github.com/KyucraftV2/JustPlayPY.git
cd JustPlayPY
python3 jeuV2.py
```

D'après `Documentations/Doc_game.txt`, il suffit de lancer `jeuV2.py`. Les invites (noms, couleurs, classes) apparaissent dans la console avant l'ouverture de la fenêtre. Je n'ai pas exécuté le jeu : son bon fonctionnement n'est pas vérifié.

## Auteurs

D'après l'historique Git et les fichiers de crédits : **Kyucraft**, **Kliklou34**, **Justin Ralite** et **saaphiir**.

## Statut

Projet archivé.
