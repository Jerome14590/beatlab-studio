# BeatLab Studio — iPad Edition

## Contenu
- `index.html` : application complète
- `manifest.webmanifest` : paramètres d'installation PWA
- `sw.js` : cache hors connexion
- `icon-192.png` et `icon-512.png` : icônes

## Installation sur iPad
Une PWA doit être publiée sur une adresse HTTPS pour être installée correctement.
1. Publiez le contenu de ce dossier sur un hébergement HTTPS (par exemple GitHub Pages ou Netlify).
2. Ouvrez l'adresse publiée dans Safari sur l'iPad.
3. Touchez Partager → Sur l'écran d'accueil → Ajouter.
4. Lancez BeatLab depuis l'icône créée. Après le premier chargement, l'application peut fonctionner hors connexion.

## Sauvegarde des morceaux
Les réglages et patterns sont sauvegardés automatiquement dans le stockage local du navigateur sur l'iPad. Utilisez aussi `Exporter JSON` pour conserver une copie dans Fichiers/iCloud Drive. `Importer JSON` permet de la recharger.

## Notes
- Le son est synthétisé par Web Audio et nécessite une première interaction (bouton Lecture) pour démarrer.
- Cette application ne dépend pas de ChatGPT une fois hébergée.
- Pour une sauvegarde durable, conservez des exports JSON : les données locales du navigateur peuvent être effacées par l'utilisateur ou le système.
