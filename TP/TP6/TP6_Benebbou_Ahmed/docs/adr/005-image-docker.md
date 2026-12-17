# ADR 005 : contenu de l'image Docker

Date : 16/12/2026 · Auteur : BENEBBOU Ahmed

## Contexte
MaintAI (API et interface) doit tourner à l'identique sur toute machine qui a Docker. Le modèle est réentraîné plus souvent que le code ne change, et la clé API est un secret.

## Options étudiées
1. Tout dans l'image (code, modèle, données) : une seule chose à livrer, mais il faut reconstruire l'image à chaque entraînement, et les données circulent avec elle.
2. Code et bibliothèques dans l'image ; modèle, données et clé fournis au lancement : image stable et sans secret, mais un oubli de volume donne une API sans modèle (503).
3. Deux images, une pour l'API et une pour l'interface : images plus légères, mais deux recettes à maintenir pour un même code.

## Décision
Option 2, avec une seule image `maintai:0.4.0` pour les deux services. Le modèle est monté en lecture seule depuis `./models`, et la clé vient de `.env`.

## Conséquences
- Changer de modèle ou de clé ne demande qu'un redémarrage.
- Les bibliothèques sont copiées avant le code : une modification du code se reconstruit en 6 s au lieu de 226 s.
- L'image pèse 1,14 Go, dont 740 Mo de bibliothèques, et l'API embarque Streamlit sans s'en servir.
- À surveiller : `model_loaded` dans `/health`, qui vaut `false` si le volume est oublié.
