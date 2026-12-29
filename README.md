# Goût et Fraîcheur

Site vitrine pour un commerce de produits locaux : présentation, actualités du magasin, avis Google et contact.

## Technologies
- HTML, CSS, JavaScript
- PHP (récupération des avis via l'API Google Places)
- Docker

## Lancer en local
    docker build -t gout-et-fraicheur .
    docker run -p 8080:80 -e API_KEY=votre_cle gout-et-fraicheur

Puis ouvrir http://localhost:8080. Le script appelle la version des avis hébergée sur Render : modifiez l'URL dans script.js pour tester getReviews.php en local.
