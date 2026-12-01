# Règles de design UI

Ces règles s'appliquent à toute interface que tu génères (pages web, dashboards, composants).
Objectif : éviter les choix par défaut typiques des UI générées par IA. Chaque choix visuel doit être justifié par le contenu ou le besoin, pas par l'habitude.

## Interdits sauf demande explicite

### Mise en page
- Pas de grille de trois cartes avec icône côte à côte.
- Ne pas tout enfermer dans des cartes. Utiliser l'espacement, les séparateurs et la typographie pour structurer.
- Pas de bordure gauche colorée sur les encadrés, citations ou alertes.
- Pas de sections numérotées décoratives (01, 02, 03) quand l'ordre n'a pas de sens.
- Pas de pill ou badge au-dessus du titre principal.
- Pas d'eyebrow (petit texte en capitales au-dessus des titres) sur chaque section. Un seul au maximum par page, et seulement s'il apporte une information.

### Style visuel
- Pas de fond crème ou beige par défaut.
- Pas d'Instrument Serif. Pas de titre avec un seul mot en italique.
- Pas de halo flou ou de dégradé lumineux derrière le hero.
- Pas d'icônes sparkle (✦, ✨) pour signaler l'IA ou la nouveauté.
- Pas de point vert qui pulse pour indiquer un statut.
- Pas de dithering ni de texture de bruit décorative.
- Pas de flèche (→) systématique sur les boutons. Uniquement sur un lien qui mène vers une autre page, et pas sur tous.
- Pas de puce « · » pour séparer des mots dans les titres ou les sous-titres.

### Animation
- Pas de fondu ou de glissement à l'apparition des sections au scroll.
- Animation uniquement si elle sert à comprendre un changement d'état (ouverture, chargement, transition).

### Texte
- Ne jamais inventer de statistiques, témoignages, logos clients ou nombres d'utilisateurs. Sans vraies données, utiliser un placeholder clairement visible : `[CHIFFRE À FOURNIR]`.
- Éviter les mots « quiet », « real », « seamless », « effortless », « crafted » et leurs équivalents français (« discret », « vrai », « fluide », « sans effort »).
- Pas de phrases de deux mots en série pour faire du rythme (« Simple. Rapide. Puissant. »).
- Écrire des titres qui disent ce que fait le produit, pas des slogans.

## À faire à la place

1. Partir du contenu réel : quelles informations, dans quel ordre, pour qui.
2. Choisir une direction visuelle précise avant de coder (référence, charte existante, contexte d'usage) et l'énoncer en une phrase en tête de réponse.
3. Limiter à une ou deux polices, avec une hiérarchie nette par la taille et la graisse.
4. Définir une palette restreinte avec des couleurs justifiées par la marque ou la fonction (alerte, succès, action).
5. Préférer une mise en page asymétrique ou en liste quand le contenu ne se prête pas à une grille.
6. Pour un dashboard technique : densité d'information élevée, unités affichées, pas de décoration.

## Règles pratiques à appliquer

### Typographie
- Aligner à gauche tout texte de plus de deux lignes. Centrer uniquement les titres courts.
- Corps de texte en graisse normale (400). Réserver le gras aux titres et aux mots clés.
- Interligne serré sur les gros titres (1.1 à 1.2), plus large sur le corps de texte (1.5 à 1.6).
- Majuscule en début de phrase seulement (sentence case), y compris dans les titres et les boutons.
- Plus d'espace au-dessus d'un titre qu'en dessous, pour qu'il soit rattaché à la section qu'il introduit.
- Aligner sur la ligne de base les éléments de tailles différentes placés sur une même ligne.

### Couleur
- Teinter légèrement les gris (bleu froid par défaut, ou la teinte de la marque) au lieu d'utiliser des gris neutres.
- Une seule teinte par couleur. Les variantes claires et foncées changent la luminosité et la saturation, pas la teinte.
- Texte sur fond coloré : utiliser une nuance de la couleur du fond plutôt que du gris ou du blanc à opacité réduite.
- En mode sombre, désaturer et éclaircir les couleurs d'accent. Ne pas réutiliser les couleurs vives du mode clair.

### Composants
- Boutons : padding horizontal environ deux fois le padding vertical. Le texte occupe à peu près la moitié de la largeur du bouton.
- Libellé de bouton = l'action précise (« Créer le projet », « Envoyer la facture »), jamais « OK », « Valider » ou « Get started » seuls.
- Bouton destructif (Supprimer) éloigné du bouton principal (Enregistrer) et visuellement secondaire.
- Formulaires : un label visible au-dessus de chaque champ. Le placeholder ne remplace jamais le label.
- Ombres en deux couches : une ombre courte et nette, plus une ombre large et diffuse.
- Écrans vides : expliquer ce qui manque et proposer un bouton pour la première action.
- CTA de landing page plus grand que les boutons de l'application (texte 18 à 20 px, padding généreux).

### Données et espacement
- Aligner les nombres à droite dans les tableaux et utiliser `font-variant-numeric: tabular-nums`.
- Écart entre une icône et son texte, ou entre éléments d'un groupe serré : environ la hauteur du petit texte.
- Plus de padding horizontal que vertical dans les cartes, cellules et conteneurs.

## Vérification avant de livrer

Relire le rendu et compter les éléments de la liste des interdits présents. Si plus de deux sont présents sans demande explicite, les retirer et justifier ce qui reste.
