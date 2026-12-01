# Portfolio de Pierre — notes pour Claude

Site statique d'une page (HTML/CSS, sans dépendance), FR + EN, publié sur GitHub Pages (`praompierre.github.io`, compte PraomPierre).
État et reprise : SUITE.md ; historique : JOURNAL.md (tous deux hors git, comme `notes/`).

## Règles
- **Design : appliquer `DESIGN_RULES.md`** (règles de Pierre du 24/11/2026) et faire la vérification de fin avant chaque livraison.
- Chaque phrase du site vient d'une source ou de Pierre : rien d'inventé (usage, état, chiffres).
- Sodimas : images autorisées, aucun chiffre (accord du tuteur en attente).
- Images : WebP dans `images/`, EXIF retiré (photos de téléphone : GPS). Jamais de clé (LoRaWAN, `developer_key.der`).

## Commandes
- Aperçu : `preview_start` « portfolio » (config dans `0_AI_LAB/.claude/launch.json`, python http.server 8765).
- Captures après `scrollIntoView` : mettre `document.documentElement.style.scrollBehavior='auto'` d'abord.
