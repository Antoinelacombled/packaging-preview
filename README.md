# Packaging Preview

Simulateur indépendant de présentation d'une miniature et d'un titre dans un flux de vidéos. Interface originale, sans affiliation à YouTube.

## Utilisation
- Importer une image (JPG, PNG, GIF, WebP) et saisir un titre.
- Renseigner la chaîne, la durée et les vues simulées ; ajuster la position.
- Alterner entre les variantes A/B, mélanger les exemples, choisir le thème et le format ordinateur/mobile.
- Activer le mode immersion pour masquer l'éditeur (Échap pour en sortir).

Les brouillons sont stockés localement dans IndexedDB. Aucune miniature personnelle n'est envoyée au serveur. Les exemples utilisent des miniatures publiques hébergées par YouTube et des données historiques de novembre 2026 ; ils ne reflètent pas un flux personnalisé ou des statistiques en temps réel.

## Développement et hébergement
Application statique sans dépendances, API key ou installation. Ouvrir `index.html` ou lancer `python3 -m http.server 8000` dans le dossier. GitHub Pages publie la branche `main` à la racine du dépôt.

Site : https://antoinelacombled.github.io/packaging-preview/
