# Cellule 9

Dix pièces, deux personnes. Escape game coop en première personne, dans le navigateur. Pas d'installation, pas de compte.

## Jouer
1. Un joueur choisit son avatar et clique sur « Créer une salle ».
2. Il envoie le lien à son partenaire, qui le ferme dans son navigateur : la partie démarre.

Chacun voit des indices différents. Il faut se parler (chat intégré) pour résoudre les verrous et les panneaux.

## Commandes
- Ordinateur : flèches ou WASD pour bouger et tourner, glisser la souris pour regarder, E ou clic pour examiner, M pour couper le son.
- Téléphone : pavé à l'écran et bouton OUVRIR.

## Ce qu'il y a dans une pièce
- Trois énigmes : un verrou à chiffres (coupé en deux entre les joueurs), un panneau de symboles à reproduire dans l'ordre, un panneau de lampes à mettre dans le bon état.
- Les pièces sont générées à partir du code de la salle : les deux joueurs ont toujours la même pièce.
- Plus on avance, plus les verrous sont longs et les pièces grandes.

## Technique
- Un seul fichier `index.html`, rendu en raycasting sur canvas, son synthétisé avec la Web Audio API (rien à télécharger).
- Connexion P2P via PeerJS (WebRTC). L'hôte est la référence pour l'état de la partie.
- Aucune donnée n'est stockée sur un serveur de jeu.
