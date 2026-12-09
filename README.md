# c ici — Prototype type Zelda (Tears of the Kingdom)

## 🎮 Fichier à ouvrir pour jouer : `c-ici.html`

Ouvrez simplement **`c-ici.html`** dans votre navigateur (double-clic, ou clic droit → Ouvrir avec → Chrome/Firefox/Edge). Une connexion internet est nécessaire au premier chargement (la bibliothèque 3D est chargée depuis un CDN).

## Commandes

| Action | Touche |
|---|---|
| Bouger / courir / sauter | ZQSD (ou WASD) / Maj / Espace |
| Saisir / lâcher un objet (Ultrahand) | E |
| Pivoter l'objet en main : tangage / lacet / roulis | I/K · J/L · U/O |
| Souder l'objet en main à une cible | Clic gauche (objet en main) |
| Attaquer à l'épée | Clic gauche |
| Fusionner un objet proche avec l'épée (Fuse) | F |
| Rembobiner le temps (Recall, 15 s) | T |
| Traverser le plafond de la grotte (Ascend) | G (sous la dalle de pierre) |

## À tester

1. **Ultrahand** : approchez-vous des planches et roues près du rocher à l'ouest, saisissez avec `E`, pivotez, puis soudez avec un clic gauche sur une autre pièce.
2. **Fuse** : visez une planche ou une roue avec `F` pour la greffer à l'épée (dégâts augmentés), puis frappez les ennemis.
3. **Recall** : poussez/laissez tomber des objets, appuyez sur `T` pour les faire revenir en arrière.
4. **Ascend** : placez-vous sous la dalle de pierre (grotte à l'est), appuyez sur `G` pour traverser le plafond et remonter au sommet.

## Stack du prototype

- HTML + Three.js (CDN) — aucun build, aucun serveur requis
- Physique simplifiée (gravité + collisions AABB) suffisante pour la démo des 4 mécaniques
