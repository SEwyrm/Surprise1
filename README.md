# Cellule 9

Escape game coop en première personne, à deux, dans le navigateur. Pas d'installation, pas de compte.

## Jouer
1. Un joueur clique sur « Créer une salle » et envoie le lien à son partenaire.
2. Le partenaire ouvre le lien : la partie démarre à deux.

Chacun voit des indices différents. Il faut se parler (chat intégré) pour résoudre le verrou et le panneau de leviers.

## Commandes
- Ordinateur : flèches ou WASD pour bouger et tourner, glisser la souris pour regarder, E ou clic pour examiner.
- Téléphone : pavé à l'écran (▲ ◀ ▶ ▼) et bouton OUVRIR.

## Technique
- Un seul fichier `index.html`, rendu en raycasting sur canvas.
- Connexion P2P via PeerJS (WebRTC). L'hôte est la référence pour l'état de la pièce.
- Aucune donnée n'est stockée sur un serveur de jeu.

## Structure des mini-jeux
- `OBJS` : objets interactifs et leurs textes.
- `apply()` : règles partagées (verrou, leviers).
- Pour ajouter une énigme, ajouter un objet dans `OBJS`, un type d'interaction dans `openObj()`, et ses règles dans `apply()`.

## Solutions (ne pas publier si vous voulez garder le secret)
- Verrou : 4729
- Leviers : haut, bas, haut
