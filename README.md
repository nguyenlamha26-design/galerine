# Galerine

Des fonds d'écran vivants, à toucher et à personnaliser. Chacun est un seul fichier HTML, sans dépendance, qui garde ses réglages sur l'appareil.

| Fond d'écran | Ce qu'on peut faire | Outil caché |
| --- | --- | --- |
| `etang-koi/` | ondes, nourrir les koïs, déplacer les nénuphars | liste de tâches |
| `jardin-zen/` | ratisser le sable, déplacer les pierres, secouer le sakura | minuteur de concentration |
| `fenetre-pluie/` | dessiner dans la buée, son de pluie | bloc-notes |
| `prairie/` | l'herbe s'écarte, planter des fleurs, ciel à l'heure réelle | horloge et pensée du jour |
| `chambre-lofi/` | platine qui tourne, lampe, pluie ou neige à la fenêtre | radio lo-fi composée en direct |
| `chat-dodo/` | caresser le chat (cœurs, ronron), guirlande | mot doux du jour |
| `ruelle-tokyo/` | lanternes qui se balancent, néons, reflets sous la pluie | kana (hiragana, katakana) |
| `cafe-pluie/` | remplir la tasse, essuyer la buée, lampe | ambiance sonore (pluie, café, tasses) |
| `nuages-pastel/` | déplacer et chatouiller les nuages, montgolfières | comptes à rebours |
| `fuji-printemps/` | coup de vent dans les cerisiers, trois lumières | planning de la semaine |
| `ville-crepuscule/` | allumer les fenêtres, étoiles filantes, train | humeur du jour |
| `meduses/` | faire naître des méduses, les écarter | objectifs du mois |
| `ocean-couchant/` | reflets, mouettes, vague sur le sable | journal de gratitude |
| `campagne-ete/` | train de campagne, tournesols, vent dans les rizières | carnet de lecture |
| `ciel-etoile/` | tracer des constellations, étoiles filantes, aurore | suivi d'habitudes |
| `lampe-lave/` | remuer la lave, ajouter des bulles | suivi de l'hydratation |
| `feu-de-camp/` | ajouter des bûches, attiser les braises, neige | respiration guidée |

## Deux formats

- **Images** (`images/galerine-<nom>-<taille>.jpg`) : `hd` 1920 × 1080, `qhd` 2560 × 1440, `4k` 3840 × 2160, `telephone` 1170 × 2532. Elles s'installent sans rien d'autre : clic droit › *Définir comme arrière-plan du Bureau* (Windows), *Définir l'image du bureau* (Mac), ou *Utiliser en fond d'écran* sur le téléphone. `galerine-images.zip` contient les tailles HD, QHD et téléphone.
- **Version animée** (`<nom>/index.html`, ou `galerine-animes.zip`) : avec [Lively Wallpaper](https://www.rocksdanister.com/lively/) sur Windows (régler l'entrée du fond d'écran sur *Clavier* pour écrire dans les outils), [Plash](https://sindresorhus.com/plash) sur Mac, ou dans un navigateur avec F11.

## Atelier

`atelier/` compose un fond d'écran personnel : une photo (gardée sur l'appareil, jamais envoyée), une scène Galerine ou un dégradé ; des éléments à glisser (horloge, calendrier du mois, tâches, minuteur, citation, compte à rebours) ; des effets (pétales, neige, pluie, lucioles, bulles, feuilles, étoiles) et un mouvement de la photo (zoom lent, suit la souris).

- **Image** : JPG à la taille choisie. L'horloge et le minuteur n'y figurent pas, puisqu'ils changent avec le temps.
- **Version animée** : un seul fichier HTML qui contient la photo, le moteur de rendu (`<script id="moteur">`) et le lecteur (`lecteur()`). Les tâches s'y cochent et le minuteur démarre d'un clic.

## Développement

- Aperçu local : configuration `galerine` de `.claude/launch.json` (port 8774).
- Mode image : `<nom>/index.html?fond&w=1920&h=1080` cache les outils et fixe la taille (la prairie accepte aussi `&ciel=10` pour l'heure du ciel). Les images sont des captures de ce mode avec Edge sans écran (`--headless=new --window-size` un peu plus grand que l'image, puis recadrage en haut à gauche).
- Aperçus de la galerie (`apercus/`) : l'image HD réduite à 1100 px, et l'image téléphone réduite à 700 px (`-portrait`) pour les cartes en hauteur.
- Les dix fonds ajoutés en dernier partagent un petit kit (panneau en verre, réglages, mode image, toile nette) recopié tel quel dans chaque fichier, pour que chacun reste autonome.
- Après avoir modifié un fond d'écran, refaire ses images, ses aperçus et les deux zips.
- En ligne : https://nguyenlamha26-design.github.io/galerine/ (dépôt `galerine`, publié depuis la branche `main`).
