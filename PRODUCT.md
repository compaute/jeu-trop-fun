# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Des potes adultes, réunis dans la même pièce pour une soirée, chacun avec son propre téléphone. Ils veulent entrer dans la partie en quelques secondes et enchaîner les manches. L'un d'eux est l'hôte : il crée la partie, règle les paquets de mots et fait avancer la manche.

## Product Purpose

« Zgeg à l'air » réunit huit jeux de soirée sur une télé, avec les téléphones comme manettes. Le premier, « Qui est le gros bébé Cadum qui ment ? », est un Undercover : tout le monde reçoit le même mot, sauf un joueur qui en a un proche et ne le sait pas. On donne des indices, on vote, on démasque. Première sortie : le Nouvel An 2026-2027. Il doit ensuite resservir aux prochaines soirées du groupe. C'est réussi si tout le monde joue sans explication et redemande une manche.

## Positioning

Chacun rejoint depuis son téléphone en scannant un QR code et en tapant un prénom : ni appli, ni compte.

## Operating Context

- Déroulement : accueil, salon (chacun entre par QR code), menu des huit jeux une fois tout le monde là, partie, puis retour au menu.
- En soirée, sur téléphone, avec du bruit et peu d'attention disponible.
- Une manche : mot secret, indices, vote, révélation du rôle, score. Les scores se cumulent d'une manche à l'autre.
- Avec une télé : elle affiche le jeu et arbitre, sans être un joueur. Le premier joueur entré est chef de partie et pilote depuis son téléphone. Sans télé, le téléphone de celui qui crée la partie arbitre.
- La page de l'arbitre doit rester ouverte.
- Chaque joueur peut se prendre en photo : sa tête remplace son personnage, et celle du bébé quand il est démasqué.

## Capabilities and Constraints

- De 2 à 20 joueurs. À deux, Undercover et Le Dessin Saboté deviennent un pari (même mot ou pas), Qui a écrit ça ? mélange des confessions inventées par le jeu, et Le Tribunal des Preuves devient vrai ou faux entre l'accusé et l'autre joueur. La Patate Chaude et Enchères de Savoir gardent leurs règles. Rôles : Civil, Undercover, Mister White (sans mot, il peut tenter de deviner celui des civils quand il est éliminé).
- Avec une télé, sept autres jeux au choix du chef : Qui a écrit ça ?, La Patate Chaude, Enchères de Savoir, Le Dessin Saboté, Le Tribunal des Preuves, Le Bonneteau, Le Démineur. Tous partagent la même direction artistique (voir `DESIGN.md`) et ont chacun leur scène 3D (Three.js, chargé sur la télé seulement). Sans WebGL, la télé repasse en affichage 2D.
- Le Bonneteau : la télé montre la balle, mélange les gobelets de plus en plus vite, chacun parie sur un numéro depuis son téléphone (choix verrouillé). Six niveaux au choix du chef, dans les réglages, au lancement ou entre deux tours : très simple, simple, moyen (par défaut), tous à 3 gobelets ; dur et extrême à 4 ; hardcore à 5, avec doubles échanges, rondes et feintes. Une bonne réponse vaut 100 points jusqu'en moyen, 150 en dur, 200 en extrême, 300 en hardcore, le double au dernier tour. La position de la balle ne part jamais sur les téléphones avant le verdict.
- Le Démineur : du pur hasard. Une grille commune, chacun touche une case à son tour en 10 secondes, un seul toucher suffit. Rien dessous : 50 points. Une bombe : 50 points en moins et une gorgée, puis c'est au suivant. Ni chiffres, ni drapeaux, ni combo. Grille de 6 par 6 avec 1 bombe pour 4 cases par défaut, réglable. La manche s'arrête quand il n'y a plus de bombe ou plus de case vide.
- Mode Soirée (télé ou chef) : affiche ou masque toute mention de boire. Réduire les animations et couper le son : réglages propres à chaque appareil. Le son des téléphones est coupé par défaut.
- Chaque envoi depuis un téléphone est confirmé par l'arbitre (« Envoi… », puis « Envoyé ») et renvoyé s'il se perd, sans compter double.
- Enchères de Savoir : 45 secondes pour la première mise, puis 15 secondes après chaque surenchère. Pour tenir parole : 60 secondes jusqu'à 10 réponses, 90 jusqu'à 20, 120 au-delà. Tout s'arrête plus tôt si les autres passent ou si le compte est bon. 30 points par réponse promise si c'est tenu, 400 maximum par lot. Sinon 15 points en moins par réponse, 200 au plus, et 50 points aux autres.
- Qui a écrit ça ? : dix confessions au maximum par partie, tirées au hasard en servant d'abord chaque auteur une fois.
- Contenu Trash ou Soft, à choisir par jeu dans les réglages, Trash par défaut (pour adultes) : questions de Qui a écrit ça ?, catégories de La Patate Chaude, accusations du Tribunal, 150 de chaque dans les deux versions.
- Mode Soirée allumé : une gorgée pour qui saute sur une mine, prend la patate ou se trompe de gobelet (ne pas répondre compte comme raté). Éteint, aucune mention de boire.
- La Patate Chaude : 200 points en moins pour qui explose, 50 en plus pour chacun des autres. La bombe explose au hasard, entre 4 et 34 secondes, 12 à 13 en moyenne. Aucun écran ne reçoit l'échéance : ni chrono, ni mèche qui raccourcit. L'humeur de la patate, ses clignotements et son tic-tac sont tirés au sort et ne veulent rien dire.
- Barème visé, vérifié sur 400 parties simulées par jeu : le premier d'une partie à cinq finit entre 340 et 760 points dans la plupart des jeux. La Patate Chaude plafonne à 250. Le Bonneteau peut dépasser 1000 en hardcore, où il est surtout une loterie.
- Contenu : 300 débuts de confession, 300 catégories et 300 accusations (moitié Trash, moitié Soft), 150 lots, 150 paires de dessins. Rien ne se répète tant qu'une liste n'est pas épuisée.
- Les scores s'additionnent d'un jeu à l'autre. Undercover : 100 (Civil), 250 (Undercover), 300 (Mister White).
- `stable.html` : version précédente, Undercover seul, gardée en secours.
- Paquets : manga et anime, films, séries, jeux vidéo, musique, dessins animés, classiques, Nouvel An, entre potes, et mots écrits par l'hôte.
- Un seul fichier `index.html`, sans étape de build, hébergé sur GitHub Pages (dépôt `compaute/jeu-trop-fun`).
- Connexion par trois méthodes indépendantes (liaison directe, relais Nostr, serveurs MQTT de secours). Une seule suffit. Ce sont des services publics gratuits, sans garantie de disponibilité.
- Prénoms, mots et photos sont chiffrés entre chaque joueur et l'arbitre. Les photos restent sur les appareils des joueurs de la partie.

### À préserver

- Rejoindre par QR code, sans compte.
- Le vote secret, chacun sur son téléphone.
- L'humour sans filtre est permis.

### Non décidé

- Les indices se donnent aujourd'hui à voix haute. Ce point n'a pas été retenu comme intouchable.
- Aucun joueur à distance n'est prévu pour l'instant.

## Brand Commitments

- Nom de l'ensemble : « Zgeg à l'air ». « Qui est le gros bébé Cadum qui ment ? » est le nom du jeu Undercover.
- Les autres jeux : Qui a écrit ça ?, La Patate Chaude, Enchères de Savoir, Le Dessin Saboté, Le Tribunal des Preuves, Le Bonneteau, Le Démineur.
- Langue : français, tutoiement, ton moqueur entre potes.

## Evidence on Hand

- 449 paires de mots sur les six thèmes demandés, plus 110 paires dans les paquets classiques, Nouvel An et entre potes, toutes dans `index.html`.
- Aucun retour de joueurs pour l'instant : ne pas en inventer.

## Product Principles

1. Entrer dans la partie doit prendre quelques secondes, sans rien installer.
2. Le jeu se passe entre les gens : le téléphone distribue, compte et révèle, il ne remplace pas la discussion.
3. Rien ne doit trahir un rôle avant la révélation.
4. Une coupure de réseau ne doit jamais faire perdre la partie.
