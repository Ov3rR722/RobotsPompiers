# Robots pompiers – code Python

Prototype du simulateur d'une équipe de robots pompiers (mini-projet TER UML).
Le code est livré en quatre versions de plus en plus complètes ; **`v3` est la version finale**.

| Dossier | Contenu |
|---|---|
| `v0/` | Un robot, un feu, affichage dans la console |
| `v1/` | + obstacles contournés par le plus court chemin, réservoir pour remplir l'eau |
| `v2/` | + fenêtre graphique (schéma IHM) : ▷ ⏸ ■, vitesse, placement du robot et des feux, rapport |
| `v3/` | + plusieurs robots (roues, pattes, chenilles), le Manager qui répartit les feux, carte en niveaux de gris, feux automatiques |
| `tests/` | Tests automatiques (19 tests) |

## 1. Installation

Installer **Thonny** (<https://thonny.org>) : il contient Python et tout ce qu'il faut.
Aucun package supplémentaire à installer.

## 2. Lancer le programme

1. Dans Thonny, ouvrir le fichier `main.py` de la version voulue (`v3/main.py` pour la version finale).
2. Cliquer sur ▶ (ou touche F5).

Pour `v0` et `v1`, la simulation s'affiche dans la console de Thonny. Pour `v2` et `v3`, une fenêtre s'ouvre.

### Utilisation de la fenêtre (v3)

| Action | Comment |
|---|---|
| Lancer / reprendre, pause, arrêter et revenir au départ | ▷, ⏸, ■ |
| Vitesse | « Accélérer » : de 1 à 20 ticks par seconde |
| Charger une carte | « Charger une carte… » puis un fichier `.pgm`, par exemple `cartes/foret.pgm` (blanc = facile, gris = lent, noir = obstacle) |
| Ajouter un robot | choisir Roues, Pattes ou Chenilles puis « Ajouter ⊕ » : il part du réservoir |
| Ajouter un feu | clic sur la carte (avec la puissance indiquée) ou « Aléatoire ⊕ » |
| Supprimer un robot ou un feu | le sélectionner dans sa liste puis « Supprimer ⊖ » |
| Feux automatiques | « Automatique » : un nouveau feu tous les 20 ticks (5 feux actifs au plus) |

La carte ne se modifie qu'avant de lancer, ou après ■.

## 3. Lancer les tests

Dans Thonny, ouvrir un fichier du dossier `tests` puis cliquer sur ▶. Chaque fichier affiche `OK` à la fin
(19 tests en tout). Les tests n'ouvrent aucune fenêtre : pour l'interface, `tkinter` est remplacé par une
imitation (`tests/faux_tkinter`) qui enregistre les dessins et simule les clics.

## 4. État des lieux

### Testé et fonctionnel

| Fonctionnalité | Version | Comment c'est vérifié |
|---|---|---|
| Un robot rejoint le feu et l'éteint | v0 | `test_v0_un_robot_eteint_le_feu` : feu éteint au tick 18 |
| Plus court chemin qui contourne les obstacles | v1, v3 | `test_v1_obstacles_et_reservoir` (le robot ne passe jamais sur un obstacle), `test_le_chemin_contourne_un_mur` |
| Retour au réservoir quand l'eau est épuisée, puis reprise | v1, v3 | `test_v1_obstacles_et_reservoir`, `test_le_robot_retourne_remplir_son_reservoir` |
| Plusieurs feux éteints l'un après l'autre par un robot | v2 | `test_v2_plusieurs_feux_en_console` |
| Terrain difficile (niveaux de gris) évité quand un détour coûte moins | v3 | `test_le_terrain_difficile_est_evite_s_il_y_a_mieux` |
| Destination inaccessible détectée | v3 | `test_destination_inaccessible` |
| Chargement d'une carte PGM, refus d'un fichier qui n'en est pas une | v3 | `test_chargement_de_la_carte_pgm`, `test_fichier_qui_n_est_pas_une_image_pgm` |
| Protocole du Manager : un robot occupé refuse | v3 | `test_un_robot_occupe_refuse` |
| Protocole du Manager : chaque feu va au robot libre le plus proche | v3 | `test_le_manager_choisit_le_robot_le_plus_proche` |
| Les robots libres en surplus aident sur un feu déjà attribué | v3 | `test_les_robots_libres_en_plus_aident_sur_un_feu` |
| Scénario complet (3 robots, 3 feux) terminé | v3 | `test_scenario_de_demonstration`, `test_v3_equipe_de_robots_en_console` |
| ■ remet robots et feux dans leur état de départ | v3 | `test_arreter_remet_tout_au_depart` |
| Mode automatique : de nouveaux feux apparaissent (5 actifs au plus) | v3 | `test_mode_automatique_cree_des_feux` |
| Placement interdit sur un obstacle ou sur le réservoir | v3 | `test_un_feu_ne_peut_pas_etre_sur_un_obstacle_ni_sur_le_reservoir` |
| Suppression d'un robot (retiré du Manager et de l'horloge) | v3 | `test_supprimer_un_robot_le_retire_de_l_horloge` |
| Boutons de la fenêtre : ajout et suppression de robots et de feux, clic sur la carte, vitesse, ▷ ⏸ ■, carte PGM, carte invalide, mode automatique | v3 | `test_tous_les_boutons` (avec l'imitation de `tkinter`) |

### À savoir / limites connues

- Les robots se déplacent sur 4 directions (pas de diagonales) ; plusieurs robots peuvent occuper la même case.
- Seules les images **PGM** (`.pgm`) sont lues. Depuis GIMP : « Exporter sous… » puis choisir le format PGM.
  Le réservoir est placé sur la première case libre en partant du coin en bas à gauche.
- La carte d'exemple `cartes/foret.pgm` est vide au chargement : il faut y ajouter des robots et des feux.
- En mode automatique la simulation ne s'arrête pas d'elle-même : utiliser ⏸ ou ■.
- Le modèle UML livré décrit la version de base (un robot, un feu) ; les versions v1 à v3 l'étendent
  (réservoir, interface, Manager et types de robots).
