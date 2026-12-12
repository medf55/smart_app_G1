# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G1  ·  **Membres :** Faris Mohamed  ·  **Date :** 12/12/2026

> Ce fichier consigne les résultats, mesures et analyses de la Séance 8 (TP6) dans `TP/TP6/TP6_Faris_Mohamed`.
> Toutes les sorties de commandes, durées de build et réponses HTTP proviennent d'exécutions réelles avec Docker Desktop.

---

## 1. Mise en place (dans `TP/TP6/TP6_Faris_Mohamed`)

Sortie de `docker run hello-world` (première ligne) et de `docker version` (lignes Client et Server) :

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.

Client:
 Version:           29.8.2
 API version:       1.56
 OS/Arch:           windows/amd64
 Context:           desktop-linux

Server: Docker Desktop 4.95.0 (242831)
 Engine:
  Version:          29.8.2
  API version:      1.56 (minimum version 1.40)
  OS/Arch:          linux/amd64
```

Dernière ligne de `python -m pytest` après la mise en place :

```text
============ 5 failed, 33 passed, 4 warnings in 148.87s (0:02:28) =============
```

*(Les 5 échecs proviennent de `tests/test_docker.py`, car `Dockerfile`, `.dockerignore`, `compose.yaml` et `ui/app.py` n'étaient pas encore complétés.)*

---

## 2. Image et conteneur (pendant le premier build)

1. **Quelle différence entre une image et un conteneur ?**
   Une **image** (`maintai:0.4.0`) est un modèle figé en lecture seule produit par `docker build` (couches système, Python, bibliothèques et code). Un **conteneur** (`maintai-api`) est une instance vivante et isolée exécutée à partir de cette image, avec ses propres processus, son réseau et ses options de lancement (`-p`, `-v`, `--env-file`).
2. **Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?**
   Pour exploiter le **cache de couches** de Docker : l'étape `RUN pip install` est longue (~8 minutes au premier build), alors que `requirements-docker.txt` change rarement. En la plaçant avant `COPY maintai`, toute modification du code Python invalide uniquement les couches suivantes et réutilise le `pip install` en cache (~1,4 s).
3. **Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?**
   Parce que le modèle `models/model.joblib` (monté depuis le PC) a été sérialisé avec `scikit-learn==1.8.0` (`model_info.json`). Une borne ouverte `>=1.5` installerait une version plus récente (ex. `1.9.1`), provoquant un `InconsistentVersionWarning` voire un plantage à la désérialisation.
4. **Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?**
   L'image de production sert uniquement à **servir** l'API et l'interface Streamlit : on n'y entraîne pas de modèle, on n'y versionne pas les données et on n'y exécute pas les tests. Exclure ces outils garde l'image plus légère et réduit sa surface d'attaque.

---

## 3. Sprint 1 : le Dockerfile

Votre `Dockerfile` :

```dockerfile
# Image de MaintAI : le code et ses bibliothèques, sans les données ni le modèle.
# Construire : docker build -t maintai:0.4.0 .

FROM python:3.11-slim

WORKDIR /app

COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt

COPY maintai ./maintai
COPY ui ./ui

ENV MAINTAI_MODELS_DIR=/app/models \
    MAINTAI_DATA_PATH=/app/data/sensors.csv

EXPOSE 8000
CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Build | Durée | Taille de l'image (`docker images`) |
|---|---:|---|
| premier build | `662 s` (~11 min 02 s) | `1.14GB` (contenu `261MB`) |
| après une modification de `maintai/predict.py` | `1.38 s` | `1.14GB` (contenu `261MB`) |

Que signifie `CACHED` dans le journal du second build ?

`CACHED` indique que Docker a vérifié que ni l'instruction ni les fichiers copiés pour cette couche (`WORKDIR /app`, `COPY requirements-docker.txt .`, `RUN pip install ...`) n'ont changé depuis le build précédent : il réutilise directement la couche déjà stockée localement sans la réexécuter.

---

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` :

```bash
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "%cd%\models:/app/models:ro" maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | `200` · `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | `401` · `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | `200` · `{"failure_probability":0.9553,"alert":true,"threshold":0.3,"model_version":"2026-12-12T15:27:39Z"}` |

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

- `GET /health` répond `200` avec `{"status":"ok","model_loaded":false}`.
- `POST /v1/predict` (avec la clé) répond `503` : `{"detail":"Modèle non chargé : lancez python -m maintai.train puis redémarrez l'API"}`.
L'image ne contenant pas `models/`, le dossier `/app/models` n'existe pas dans le conteneur sans le montage `-v` : `Predictor.load()` lève `FileNotFoundError` au démarrage (`lifespan`).

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

- `docker logs test` affiche : `Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)` (le serveur démarre normalement).
- `http://localhost:8002/health` échoue côté hôte (`RemoteProtocolError: Server disconnected without sending a response`).
Dans un conteneur, `127.0.0.1` n'écoute que le trafic interne à ce conteneur ; la redirection de port `-p 8002:8000` depuis l'hôte ne peut atteindre uvicorn que s'il écoute sur toutes les interfaces (`--host 0.0.0.0`).

---

## 5. Sprint 2 : Docker Compose

Votre `compose.yaml` :

```yaml
services:
  api:
    build: .
    image: maintai:0.4.0
    env_file: .env                     # MAINTAI_API_KEY, comme au TP2
    ports:
      - "8000:8000"                    # PC:conteneur
    volumes:
      - ./models:/app/models:ro

  ui:
    image: maintai:0.4.0
    command: ["python", "-m", "streamlit", "run", "ui/app.py", "--server.address=0.0.0.0", "--server.port=8501", "--server.headless=true"]
    environment:
      - MAINTAI_API_URL=http://api:8000
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data:ro
    depends_on:
      - api
```

Sortie de `docker compose ps` :

```text
NAME                      IMAGE           COMMAND                  SERVICE   CREATED         STATUS         PORTS
tp6_faris_mohamed-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       4 seconds ago   Up 4 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6_faris_mohamed-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        4 seconds ago   Up 3 seconds   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

Elle affiche **`http://api:8000`**, lue dans la variable d'environnement `MAINTAI_API_URL` définie dans `compose.yaml` grâce à `os.getenv("MAINTAI_API_URL", "http://localhost:8000")` dans `ui/app.py`.

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```text
# Avec http://api:8000/health :
{"status":"ok","model_loaded":true}

# Avec http://localhost:8000/health :
httpx.ConnectError: [Errno 111] Connection refused
```

Dans le conteneur `ui`, `localhost` désigne **uniquement le conteneur `ui` lui-même**, où aucun serveur FastAPI n'écoute sur le port 8000. Sur le réseau Docker Compose, c'est le nom du service **`api`** (`http://api:8000`) qui résout vers l'IP interne du conteneur API.

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```text
======================= 38 passed, 4 warnings in 37.09s =======================
```

---

## 6. Décision : l'ADR 005

Rédigé dans [docs/adr/005-image-docker.md](docs/adr/005-image-docker.md). En résumé : le modèle (`models/`) et les données (`data/`) restent hors de l'image et sont montés en lecture seule (`:ro`) via des volumes au lancement afin d'éviter de reconstruire ~1,14 Go à chaque ré-entraînement et de permettre de réutiliser la même image pour plusieurs réglages. Le `.dockerignore` exclut impérativement `.env`, `models/`, `data/`, `.venv/`, `mlflow.db`, `mlruns/` et `.dvc/` pour réduire le contexte de build et empêcher toute fuite de clé API.

---

## 7. Questions de compréhension

1. **Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.**
   - **Dans l'image (`Dockerfile`) :** le système Linux + Python 3.11 (`FROM`), les bibliothèques figées (`COPY requirements-docker.txt` + `RUN pip install`), et le code (`COPY maintai`, `COPY ui`).
   - **Au lancement (`docker run` / `compose.yaml`) :** le modèle (`-v ./models:/app/models:ro`), les données pour Streamlit (`-v ./data:/app/data:ro`), le secret `MAINTAI_API_KEY` (`--env-file .env` / `env_file:`), et l'adresse interne de l'API (`-e MAINTAI_API_URL=http://api:8000`).
2. **Pourquoi la clé API n'est-elle jamais dans l'image ?**
   Une image Docker est un artefact figé souvent partagé sur un registre (Docker Hub, registre privé). Quiconque a accès à l'image peut inspecter ses couches (`docker history`, `docker run ... cat /app/.env`) et extraire la clé API en clair.
3. **Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?**
   En plus du code, des données, du modèle et des versions exactes des bibliothèques Python, Docker ajoute la **couche système complète et reproductible** (OS Linux minimal, version exacte de Python 3.11 et dépendances système), garantissant un comportement identique du PC de développement jusqu'au serveur de production.

---

## 8. Le rendu Git

- Branche et tag : branche `tp6` fusionnée dans `main` sur `https://github.com/medf55/smart_app_G1`
- Le tag `tp6` existe sur GitHub : **oui**
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? **non** (strictement exclus par `.gitignore`)

---

## 9. Ce qui reste flou

Le déploiement multi-hôtes en production (orchestrateur Kubernetes ou Docker Swarm) avec stockage distribué pour `models/` et bascule sans interruption de service lors d'une mise à jour du modèle.
