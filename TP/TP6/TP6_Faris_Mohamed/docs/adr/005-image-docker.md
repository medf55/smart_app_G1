# ADR 005 : Conteneurisation Docker — modèle hors de l'image et `.dockerignore`

Date : 12/12/2026 · Auteur : Faris Mohamed (Groupe G1)

## Contexte
MaintAI doit pouvoir s'exécuter sur n'importe quel serveur disposant de Docker sans préparation manuelle d'environnement virtuel ni risque de dérive de version de `scikit-learn` (`1.8.0`). L'architecture réunit deux services (`api` et `ui`), des données (`data/sensors.csv`), un modèle sérialisé (`models/`) qui évolue au fil des ré-entraînements (TP5) et un secret (`MAINTAI_API_KEY`). Il faut décider ce qui entre dans l'image Docker `maintai:0.4.0` et ce qui reste à l'extérieur.

## Options étudiées

### 1. Placement du modèle (`models/`) et des données (`data/`)
1. **Copier `models/` et `data/` dans l'image (`COPY models ./models`)** :
   - *Avantages :* l'image est 100 % autonome, il suffit d'un `docker run` sans option `-v`.
   - *Inconvénients :* à chaque ré-entraînement ou changement de seuil, il faut reconstruire et redistribuer une image complète de ~1,14 Go ; impossible de lancer deux configurations (`api` vs `api_strict`) avec la même image.
2. **Monter `models/` et `data/` au lancement par des volumes (`-v` / `volumes:`)** *(option retenue)* :
   - *Avantages :* séparation nette entre code+dépendances (immuables dans l'image) et artefacts ML (variables). On met à jour le modèle par un simple `docker compose restart api` (~1–2 s) sans rebuild, et on réutilise la même image `maintai:0.4.0` pour l'API, l'interface Streamlit et plusieurs variantes de modèles.
   - *Inconvénients :* exige que l'hôte fournisse les dossiers `./models` et `./data` au démarrage ; en cas d'oubli du volume, `/health` signale `"model_loaded": false` et `/v1/predict` renvoie `503`.

### 2. Contenu du `.dockerignore`
1. **Tout copier sans filtrage** :
   - *Avantages :* aucune configuration supplémentaire.
   - *Inconvénients :* inclut `.venv/`, `mlflow.db`, `mlruns/`, `.dvc/`, `data/`, `models/` et surtout `.env`, alourdissant le contexte de build de plusieurs centaines de Mo et exposant le secret `MAINTAI_API_KEY` à quiconque inspecte ou télécharge l'image.
2. **Exclure explicitement `.venv/`, `data/`, `models/`, `.env`, `mlflow.db`, `mlruns/`, `.dvc/`, `tests/`, `dist/`, `build/`** *(option retenue)* :
   - *Avantages :* contexte de build réduit à ~55 ko, builds rapides, aucune fuite de secret même en cas de `COPY . .`, et séparation entre environnement d'entraînement/test et image de production (`requirements-docker.txt` sans `mlflow`, `dvc`, `pytest`).
   - *Inconvénients :* oblige à maintenir à jour la liste des exclusions et à injecter `.env` au lancement via `--env-file .env` / `env_file: .env`.

## Décision
- **Le modèle et les données n'entrent pas dans l'image** : ils sont montés en lecture seule (`:ro`) au lancement via des volumes (`./models:/app/models:ro` pour `api`, `./data:/app/data:ro` pour `ui`).
- **Le secret `.env`, les artefacts MLflow/DVC, les données, les modèles et les tests sont exclus par `.dockerignore`**, et le `Dockerfile` ne copie que `requirements-docker.txt`, `maintai/` et `ui/` (avec les dépendances installées avant le code pour exploiter le cache Docker).

## Conséquences
- **Ce que cela facilite :** un seul build produit l'image `maintai:0.4.0` partagée entre `api` et `ui` ; une modification de code Python reconstruit l'image en ~1,4 s grâce au cache de `pip install` ; un changement de modèle ne nécessite aucun rebuild.
- **Ce qu'il faut surveiller :** vérifier la cohérence entre `requirements-docker.txt` (`scikit-learn==1.8.0`) et `models/model_info.json`, et penser à redémarrer le conteneur `api` après chaque ré-entraînement (`lifespan` charge le modèle une seule fois au démarrage).
