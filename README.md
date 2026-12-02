# EFB A320

EFB personnel pour consulter ses propres manuels A320 (FCOM, FCTM, QRH, MEL) : sommaire, recherche plein texte, épingles par catégorie, checklist, annotations, écran partagé, modes jour / crépuscule / nuit.

Ce dépôt ne contient que le code de l'application. Aucun manuel n'y est stocké : les PDF sont chargés depuis l'appareil et restent dessus.

Ne jamais déposer de PDF dans ce dépôt.

## Fichiers

- `index.html` : l'application
- `sw.js` : fonctionnement hors ligne (changer `VERSION` à chaque mise à jour)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` : installation sur l'écran d'accueil
- `pdf.min.js`, `pdf.worker.min.js` : moteur PDF (pdf.js 3.11.174, licence Apache 2.0)

Police B612 incluse (licence libre Eclipse / OFL).
