# Ticket de sortie · Séance 8

**Nom :** Faris Mohamed · **Groupe :** G1  
**Date :** 12/12/2026

---

### 1. Quelle différence entre une image et un conteneur ?
- Une **image** (`maintai:0.4.0`) est un modèle figé en lecture seule issu du `Dockerfile` : elle contient le système Linux minimal, Python 3.11, les bibliothèques et le code de l'application.
- Un **conteneur** (`maintai-api`) est une instance vivante et isolée exécutée à partir de cette image, avec ses propres processus, son réseau et ses montages de volumes/variables d'environnement au moment du lancement.

---

### 2. Pourquoi le modèle n’est-il pas dans l’image ?
Parce que le modèle (`models/model.joblib`) et les données changent à un rythme différent du code (à chaque ré-entraînement ou changement de seuil, TP5). En le laissant hors de l'image et en le montant via un volume (`./models:/app/models:ro`), on évite de reconstruire et de distribuer une image de ~1,14 Go à chaque mise à jour du modèle, et on peut lancer plusieurs conteneurs avec des modèles ou seuils différents à partir de la même image.

---

### 3. Pourquoi `ui` appelle-t-il `http://api:8000` et pas `localhost` ?
Dans un conteneur, `localhost` désigne **uniquement ce conteneur lui-même** (`ui`), où aucun serveur uvicorn ne tourne sur le port `8000`. Docker Compose place `api` et `ui` sur un même réseau privé et fournit un DNS interne qui résout le nom du service **`api`** vers l'adresse IP du conteneur API, accessible sur son port interne `8000`.

---

### 4. Qu’est-ce qui reste flou pour vous ?
Comment orchestrer la mise à jour d'un modèle en production sans aucune coupure de service (*zero-downtime*, par exemple avec plusieurs réplicas derrière un reverse proxy ou un rechargement à chaud contrôlé) lorsque `restart` ou `docker compose restart api` prend quelques secondes.
