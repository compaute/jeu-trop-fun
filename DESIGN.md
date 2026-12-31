---
name: "Zgeg à l'air"
description: Party game arcade néo-brutaliste, télé et téléphones
colors:
  fond: "#0E0E14"
  surface: "#1A1A26"
  accent: "#FF2A6D"
  secondaire: "#05D9E8"
  alerte: "#FFBE0B"
  encre: "#FFFFFF"
  trait: "#000000"
  texte-doux: "#BDBCD2"
typography:
  display:
    fontFamily: "Fredoka, Arial Rounded MT Bold, sans-serif"
    fontWeight: 700
    lineHeight: 1.04
  body:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  tag: "9px"
  base: "14px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.trait}"
    rounded: "{rounded.base}"
    height: "66px"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.encre}"
    rounded: "{rounded.base}"
    height: "52px"
  tag:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.trait}"
    rounded: "{rounded.tag}"
---

## Overview

Une borne d'arcade posée dans un salon : fond presque noir tramé de points, blocs de couleur pure, traits noirs, ombres dures. Tout doit se lire depuis le canapé et se toucher du pouce sans viser.

## Colors

- Trois accents seulement. Rose : action principale et camp « accusé, différent, imposteur ». Bleu : camp « acquitté, même mot, civil ». Jaune : tension, tour de jeu, gains.
- Le texte posé sur un accent est toujours noir, jamais blanc.
- Chaque jeu a une couleur dominante (`--g`) : Gros bébé Cadum rose, Qui a écrit ça ? bleu, La Patate Chaude jaune, Enchères de Savoir blanc et jaune, Le Dessin Saboté bleu, Le Tribunal des Preuves rose, Le Bonneteau blanc et jaune sur feutre `#0F382A`, Le Démineur jaune.
- Chiffres du démineur : 1 `#05D9E8`, 2 `#4ADE80`, 3 `#FFBE0B`, 4 et plus `#FF2A6D`.
- Les huit couleurs des joueurs (`COL`) servent à reconnaître quelqu'un, pas à décorer l'interface.

## Typography

Fredoka pour les titres, compteurs et mots secrets. Space Grotesk pour tout le reste. Les compteurs utilisent des chiffres tabulaires.

## Layout

- Téléphone : une colonne, l'action principale toujours en bas, collée à l'écran si la liste est longue (`.dock`).
- Télé : tout en `vh`. Un en-tête (jeu, titre, chrono), une scène, une phrase, les commandes.

## Elevation & Depth

Trait de 3 px et ombre `5px 5px 0 #000`, sans flou. Sur la télé, ces valeurs suivent la hauteur de l'écran. Un bouton pressé descend de 5 px et perd son ombre.

## Shapes

Coins de 14 px, étiquettes de 9 px. Les autocollants (gain, tampon, logo) sont légèrement inclinés, le reste est droit.

## Components

- `.flip` : carte secrète qui se retourne en 3D. Le mot n'existe dans la page que pendant l'appui.
- `.tile` : affiche d'un jeu dans le menu, double contour blanc quand elle est choisie.
- `.gain` : autocollant « +100 points ».
- `.pol` : polaroid des dessins.
- `[data-n]` : compteur qui roule jusqu'à sa valeur puis rebondit une fois.
- `#wipe` : volet de couleur entre deux manches, télé seulement. `#vig` : vignette rose dans les 5 dernières secondes. `#net` : état d'envoi sur téléphone.
- `.mine` : grille du démineur. Le doigt vise, le bouton « Creuser » confirme.
- Scènes 3D : `MeshToonMaterial` à trois paliers, contour noir par coque inversée, une `DirectionalLight` et une `HemisphereLight`, `ACESFilmicToneMapping`. Les couleurs sont corrigées (`tc`) pour rester celles du thème après le tone mapping. Aucun bloom sur l'image entière : un halo ciblé (`halo`) pour la balle et les explosions.

## Motion

- Un effet fort par moment clé : victoire, mine, explosion, verdict. Le reste se limite à un ressort court à l'entrée.
- Secousse amortie en moins d'une seconde. Arrêt sur image de 160 ms à l'impact d'une mine.
- 0,8 à 0,9 seconde entre la dernière réponse et l'annonce (`hush`), pour que tout le monde suive.
- « Réduire les animations » coupe secousses, flashs, confettis, volet et compteurs roulants. Le mélange du bonneteau reste animé, sans lui il n'y a plus de jeu.

## Do's and Don'ts

- À faire : poser tout texte sur un bloc plein quand la 3D est derrière.
- À faire : garder chaque écran jouable sans WebGL, les aplats tramés remplacent la 3D.
- À éviter : dégradés, flous, ombres douces, lueurs, nouvelles teintes d'accent.
- À éviter : une information secrète visible sur la télé.
