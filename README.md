# Chroniques de l’Astre

Jeu d’exploration incrémental en troisième personne, jouable directement dans le navigateur. Le jeu est implémenté en un unique fichier HTML : aucun moteur, dépendance ou compilation nécessaires.

## Lancer

- Ouvrir [`index.html`](index.html) dans un navigateur moderne (Chrome, Firefox, Edge ou Safari).
- Ou publier le dépôt avec GitHub Pages : **Settings → Pages → Deploy from a branch → `main` / root**.
- Les sauvegardes sont conservées dans le stockage local du navigateur. Les navigateurs privés ou le nettoyage du stockage peuvent les effacer.

## Commandes

- **WASD** : marcher ; **flèches gauche/droite** : tourner.
- **Souris** : cliquer-glisser pour pivoter la caméra ; **E** ou **Espace** : interagir.
- **H** : revenir au refuge ; **C** : atelier ; **T** : talents ; **J** : journal ; **M** : carte ; **O** : options ; **Échap** : fermer.
- Sur écran tactile : pavé directionnel et bouton d’action ; glisser à la souris est remplacé par le pilotage direct.

## Fonctionnalités présentes

- Caméra perspective et personnage visible de dos, déplacements, rotation de caméra et monde procédural stylisé en canvas.
- Récolte de ressources, vestiges narratifs, expérience, niveaux et points de talent ; arbres de progression en exploration, récolte, artisanat, endurance et connaissance astrale.
- Refuge, recettes d’artisanat, outils et installations. La lanterne, l’atelier, la paillasse et l’observatoire sont constructibles.
- Quatre régions thématiques, carte fragmentaire, journal et objectifs de campagne.
- Sauvegarde automatique locale toutes les cinq secondes, sauvegarde manuelle et reprise à la réouverture.
- Options de sensibilité, taille de texte et volume préparé pour une future ambiance sonore.
- Interface adaptative, commandes tactiles et tutoriel initial.

## Boucle conseillée

Récoltez les éclats et les matériaux en explorant. Les vestiges apportent de l’expérience et des fragments de récit. De retour au point de refuge (H), utilisez l’atelier (C) pour construire la lanterne, puis l’atelier, les outils et l’observatoire. L’observatoire ouvre progressivement les régions lorsque vous possédez assez d’essence. Chaque niveau accorde un point de talent.

## Notes

Prototype indépendant, sans ressources externes. Le décor est une illustration canvas stylisée avec avatar procédural et éléments de monde réutilisables ; c’est volontairement autonome et léger. Les effets sonores ne sont pas inclus.