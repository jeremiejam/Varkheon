# Varkheon — bande-annonce immersive

Cette branche contient une première version de la page narrative.

## Fichiers
- `index.html` : présentation, effets d'ambiance, défilement et narration vocale via la synthèse vocale du navigateur.
- `texte_original.txt` : texte source intégral, conservé sans réécriture.
- `assets/images/var-kheon.svg` : décor vectoriel sombre provisoire, animé par CSS.

## Lancer localement
Ouvrir cette page via un serveur HTTP local ou GitHub Pages. Le chargement du texte utilise `fetch()`, donc l'ouverture directe en `file://` peut être bloquée par le navigateur.

## Voix
La narration actuelle utilise la synthèse vocale française disponible sur l'appareil. Le timbre, les voix disponibles et leur rendu varient selon le navigateur et le système. Les réglages de vitesse et de hauteur donnent une intention grave et lente, mais ne remplacent pas une véritable voix off enregistrée. Un fichier MP3 professionnel pourra être ajouté ultérieurement.

## Images
Le décor SVG est une première illustration d'ambiance créée pour cette maquette. Les illustrations cinématographiques propres à chaque chapitre restent à produire et intégrer.
