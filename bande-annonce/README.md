# Varkheon — bande-annonce immersive

## Contenu
- `index.html` : expérience narrative, défilement synchronisé avec la lecture vocale, commandes de lecture et transitions d'ambiance.
- `texte_original.txt` : texte source intégral, conservé sans réécriture.
- `assets/images/var-kheon.svg` : décor principal de la citadelle.
- `assets/images/scene-tunnels.svg` : scène de la nuit des tunnels.
- `assets/images/scene-forges.svg` : scène du réveil des forges et des cendres.
- `assets/images/scene-bastion.svg` : scène du bastion et des veilles.
- `assets/images/scene-serment.svg` : scène symbolique du serment et de l'identité de la garde.

## Prévisualisation
La page doit être servie via HTTP (GitHub Pages ou serveur local). Le chargement du texte utilise `fetch()`, qui peut être bloqué lors d'une ouverture directe en `file://`.

Pour activer GitHub Pages sans toucher à la branche principale : dans les paramètres Pages du dépôt, sélectionner la branche `bande-annonce-varkheon` et le dossier `/ (root)) ne servira pas directement le sous-dossier `bande-annonce`. Il faut soit choisir un workflow de déploiement dédié, soit déplacer/copier le contenu de ce dossier à la racine d'une branche de publication dédiée. Ne pas modifier la configuration Pages du site existant sans vérifier sa source actuelle.

## Voix off
La version actuelle utilise la synthèse vocale française du navigateur. Le timbre et les voix disponibles dépendent de l'appareil et du navigateur. La vitesse et la hauteur sont réglées pour une lecture lente et grave, mais cela ne remplace pas une voix off enregistrée en MP3. Aucune imitation exacte d'une voix d'acteur n'est recherchée.

## Illustrations
Les scènes sont des illustrations vectorielles originales conçues pour cette première version. Elles changent au fil des titres de chapitres. Elles pourront être remplacées par des illustrations cinématographiques plus détaillées.
