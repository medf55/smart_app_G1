# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 16/12/2026

---

## 1. Mise en place

`docker run hello-world` et `docker version` :

```
Hello from Docker!
Client 29.9.1 / Server 29.9.1 linux
```

Dernière ligne de `python -m pytest` après la mise en place :

```
5 failed, 33 passed, 4 warnings in 51.68s
```

## 2. Image et conteneur

1. Quelle différence entre une image et un conteneur ?
   L'image est un modèle figé, en lecture seule : le système, Python, les bibliothèques et le code. Le conteneur est une exécution de cette image, avec ses processus et ses fichiers temporaires. On peut lancer plusieurs conteneurs à partir d'une seule image : c'est ce que fait `compose.yaml` avec `api` et `ui`.
2. Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?
   Docker réutilise une étape tant que ni elle ni les précédentes n'ont changé. Les bibliothèques changent rarement, le code souvent : dans cet ordre, modifier le code ne relance pas `pip install`.
3. Pourquoi `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?
   Le modèle a été sauvegardé avec la 1.8.0. Une version plus récente provoque l'`InconsistentVersionWarning` vu au TP4, avec un risque de résultats faux. La version figée rend aussi le build reproductible.
4. Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?
   L'image sert les prédictions : elle n'entraîne pas, ne gère pas les données et ne teste pas. Moins de bibliothèques, c'est une image plus légère et moins de failles possibles.

## 3. Sprint 1 : le Dockerfile

```dockerfile
# Image de MaintAI : le code et ses bibliothèques, sans les données ni le modèle.
# Construire : docker build -t maintai:0.4.0 .

# La même version de Python que sur nos PC
FROM python:3.11-slim

WORKDIR /app

# Les bibliothèques avant le code : cette étape lente reste en cache quand seul le code change
COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt

COPY maintai ./maintai
COPY ui ./ui

# Le modèle et les données arrivent au lancement, dans ces dossiers (volumes)
ENV MAINTAI_MODELS_DIR=/app/models \
    MAINTAI_DATA_PATH=/app/data/sensors.csv

EXPOSE 8000
# 0.0.0.0 : avec 127.0.0.1, l'API ne serait joignable que depuis l'intérieur du conteneur
CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Build | Durée | Taille de l'image (`docker images`) |
|---|---|---|
| premier build | 226 s | 1,14 Go sur le disque (261 Mo compressée) |
| après une modification de `maintai/predict.py` | 6 s | identique |

`pip install` représente à lui seul 740 Mo ; le code, environ 120 Ko.

Que signifie `CACHED` dans le journal du second build ?

L'étape n'a pas été exécutée : Docker a repris le résultat du build précédent, car rien n'avait changé jusque-là. Ici, `WORKDIR`, `COPY requirements-docker.txt` et `RUN pip install` sont `CACHED` ; seules les copies de `maintai` et de `ui` sont refaites.

## 4. Sprint 1 : lancer un conteneur

```
docker run -d --name test -p 8002:8000 --env-file .env -v "%cd%\models:/app/models:ro" maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | 200 `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | 401 `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | 200 `{"failure_probability":0.9553,"alert":true,"threshold":0.3,"model_version":"2026-12-16T14:41:14Z"}` |

**Piège 1.** Sans l'option `-v ...models...` :

`/health` répond `{"status":"ok","model_loaded":false}` et `/v1/predict` répond 503 « Modèle non chargé ». Le modèle n'est pas dans l'image (`.dockerignore`) : sans le volume, `/app/models` n'existe pas. L'API démarre quand même, et `model_loaded` signale le problème.

**Piège 2.** Avec `--host 127.0.0.1` :

`docker logs` ne montre aucune erreur : `Uvicorn running on http://127.0.0.1:8000`. Pourtant `http://localhost:8002/health` ne répond pas (`Empty reply from server`). Dans le conteneur, `127.0.0.1` désigne le conteneur lui-même ; les requêtes venues du PC arrivent par son interface réseau, que uvicorn n'écoute pas. Il faut `--host 0.0.0.0`.

## 5. Sprint 2 : Docker Compose

```yaml
# MaintAI en deux conteneurs : l'API et l'interface Streamlit.
# Lancer : docker compose up --build      Arrêter : docker compose down

services:
  api:
    build: .
    image: maintai:0.4.0
    env_file: .env                     # MAINTAI_API_KEY, comme au TP2
    ports:
      - "8000:8000"                    # PC:conteneur
    volumes:
      - ./models:/app/models:ro        # le modèle entraîné sur le PC, en lecture seule

  ui:
    image: maintai:0.4.0               # la même image, une autre commande
    command: ["python", "-m", "streamlit", "run", "ui/app.py",
              "--server.address=0.0.0.0", "--server.port=8501", "--server.headless=true"]
    environment:
      MAINTAI_API_URL: http://api:8000 # le nom du service : localhost serait ce conteneur
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data:ro            # les données de l'onglet « Données »
    depends_on:
      - api
```

Sortie de `docker compose ps` :

```
NAME        IMAGE           SERVICE   STATUS          PORTS
tp6-api-1   maintai:0.4.0   api       Up 11 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6-ui-1    maintai:0.4.0   ui        Up 10 seconds   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ?

`http://api:8000`. Elle vient de la variable `MAINTAI_API_URL` définie dans `compose.yaml`, que `ui/app.py` lit avec `os.getenv`.

`docker compose exec ui ...`, avec `api` puis avec `localhost` :

```
{"status":"ok","model_loaded":true}
httpx.ConnectError: [Errno 111] Connection refused
```

Compose crée un réseau où chaque service est joignable par son nom : `api` désigne le conteneur de l'API. `localhost` désigne le conteneur `ui` lui-même, où rien n'écoute sur le port 8000.

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
38 passed, 4 warnings in 48.77s
```

## 6. Décision : l'ADR 005

Une seule image sert à l'API et à l'interface, sans modèle, ni données, ni clé : ils arrivent au lancement. On change donc de modèle ou de clé sans reconstruire l'image, mais il faut livrer le dossier `models/` à part.

## 7. Questions de compréhension

1. Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ?
   Dans l'image : Python 3.11 (`FROM`), les bibliothèques (`RUN pip install`), le code (`COPY`). Au lancement : le modèle et les données (volumes, en lecture seule), la clé API (`env_file`), l'adresse de l'API (`environment`).
2. Pourquoi la clé API n'est-elle jamais dans l'image ?
   Une image se partage et se télécharge : toute personne qui l'a peut lire ses fichiers et ses variables, même ceux d'une étape précédente. Changer la clé obligerait aussi à reconstruire l'image.
3. Livrer un modèle : qu'est-ce que Docker ajoute à la liste ?
   Le système et la version de Python. Avec le code, le modèle et les versions des bibliothèques, tout l'environnement d'exécution est alors livré, et il est le même sur toutes les machines.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/medf55/smart_app_G1/pull/4 (TP3 à TP9)
- Le tag `tp6` existe sur GitHub : oui, posé par le groupe ; il ne contient pas ma version, ajoutée ensuite par la pull request
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? non

## 9. Ce qui reste flou

(à compléter)
