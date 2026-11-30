# Galerine

Des fonds d'écran vivants, à toucher et à personnaliser. Chacun est un seul fichier HTML, sans dépendance, qui garde ses réglages sur l'appareil.

| Fond d'écran | Ce qu'on peut faire | Outil caché |
| --- | --- | --- |
| `etang-koi/` | ondes, nourrir les koïs, déplacer les nénuphars | liste de tâches |
| `jardin-zen/` | ratisser le sable, déplacer les pierres, secouer le sakura | minuteur de concentration |
| `fenetre-pluie/` | dessiner dans la buée, son de pluie | bloc-notes |
| `prairie/` | l'herbe s'écarte, planter des fleurs, ciel à l'heure réelle | horloge et pensée du jour |
| `ciel-etoile/` | tracer des constellations, étoiles filantes, aurore | suivi d'habitudes |
| `lampe-lave/` | remuer la lave, ajouter des bulles | suivi de l'hydratation |
| `feu-de-camp/` | ajouter des bûches, attiser les braises, neige | respiration guidée |

## Installer

- **Windows** : [Lively Wallpaper](https://www.rocksdanister.com/lively/), bouton **+**, choisir le fichier `.html`. Pour écrire dans les outils, régler l'entrée du fond d'écran sur *Clavier*.
- **Mac** : [Plash](https://sindresorhus.com/plash), ajouter l'adresse du fond d'écran.
- **Partout** : ouvrir le fichier dans un navigateur et appuyer sur F11.

## Développement

- Aperçu local : configuration `galerine` de `.claude/launch.json` (port 8774).
- Après avoir modifié un fond d'écran, refaire `galerine-tout.zip` (un fichier `galerine-<nom>.html` par fond d'écran) et, au besoin, l'aperçu dans `apercus/` (capture 1600 × 1000, recadrée et réduite à 1100 px de large).
- En ligne : https://nguyenlamha26-design.github.io/galerine/ (dépôt `galerine`, publié depuis la branche `main`).
