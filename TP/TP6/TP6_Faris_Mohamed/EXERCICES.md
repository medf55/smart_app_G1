# Exercices · Séance 8 : Docker et Docker Compose

**Groupe :** G1  ·  **Auteur :** Faris Mohamed  ·  **Date :** 12/12/2026

> Toutes les expériences ont été exécutées dans `TP/TP6/TP6_Faris_Mohamed` avec Docker Desktop (`29.8.2`) et restaurées après chaque exercice.

---

## Exercice 1 · Quatre Dockerfile en panne

### Prédictions (avant exécution)
- `Dockerfile_A` : remplace `--host 0.0.0.0` par `--host 127.0.0.1` → `test_api_listens_on_all_interfaces` échoue ; le build réussit, le conteneur reste lancé mais `/health` échoue depuis le PC.
- `Dockerfile_B` : supprime `COPY ui ./ui` → tous les tests `test_docker.py` passent ; `api` fonctionne, mais `docker compose up` fait planter le service `ui` (`ui/app.py` introuvable).
- `Dockerfile_C` : copie `maintai` dans `./maintai_code` → tous les tests passent (`COPY maintai` est présent en début de ligne !) ; le build réussit, mais le conteneur s'arrête aussitôt avec `ModuleNotFoundError: No module named 'maintai'`.
- `Dockerfile_D` : place `COPY maintai` et `COPY ui` avant `RUN pip install` → `test_dockerfile_installs_libraries_before_copying_the_code` échoue ; le conteneur et `/health` fonctionnent quand même, mais le cache de `pip install` est perdu à chaque modification du code.

### Preuves observées

| Fichier | Dernière ligne `pytest tests/test_docker.py` | État `docker ps -a` | Dernière ligne / erreur clé `docker logs` | `/health` sur `:8002` |
|---|---|---|---|---|
| `Dockerfile_A` | `1 failed, 5 passed in 3.55s` (`test_api_listens_on_all_interfaces`) | `Up 15 seconds` | `Uvicorn running on http://127.0.0.1:8000` | `RemoteProtocolError: Server disconnected without sending a response.` |
| `Dockerfile_B` | `6 passed in 4.26s` | `Up 15 seconds` (pour `exo`) ; avec Compose : `ui` `Exited (2)` | `Error: Invalid value: File does not exist: ui/app.py` (logs `ui`) | `200 {"status":"ok","model_loaded":true}` (sur `api`) |
| `Dockerfile_C` | `6 passed in 2.96s` | `Exited (1) 14 seconds ago` | `ModuleNotFoundError: No module named 'maintai'` | `ConnectError [WinError 10061]` |
| `Dockerfile_D` | `1 failed, 5 passed in 3.09s` (`test_dockerfile_installs_libraries_before_copying_the_code`) | `Up 15 seconds` | `Uvicorn running on http://0.0.0.0:8000` | `200 {"status":"ok","model_loaded":true}` |

### Réflexion
- **Les deux erreurs qui laissent tous les tests verts :** `Dockerfile_B` (absence de `COPY ui ./ui`, car `test_docker.py` ne vérifie que `COPY maintai`) et `Dockerfile_C` (`COPY maintai ./maintai_code`, car la ligne commence bien par `COPY maintai` mais la destination dans le conteneur est mauvaise). Ces tests statiques ne vérifient pas le résultat d'exécution dans le conteneur.
- **L'erreur qui ne casse rien aujourd'hui mais fait perdre du temps à chaque build :** `Dockerfile_D`, qui réexécute `pip install` dès qu'un fichier `.py` change.

---

## Exercice 2 · Le cache, chronométré

### Prédictions
- Cas 1 (`# exercice 2` dans `maintai/predict.py`) : étapes `[1/6]` à `[4/6]` en cache → quelques secondes.
- Cas 2 (`# exercice 2` dans `requirements-docker.txt`) : seule `[2/6]` (`WORKDIR`) en cache → `pip install` se relance entièrement.
- Cas 3 (`Dockerfile_D` + `# exercice 2` dans `maintai/predict.py`) : `COPY maintai` est à l'étape `[4/6]`, avant `RUN pip install` (`[6/6]`) → `pip install` se relance aussi.

### Preuves observées

| Cas | Durée totale | Étapes `CACHED` | Étapes réexécutées |
|---|---:|---|---|
| 1. `# exercice 2` dans `maintai/predict.py` | **`1.53 s`** | `[2/6] WORKDIR`, `[3/6] COPY requirements-docker.txt`, `[4/6] RUN pip install` | `[5/6] COPY maintai`, `[6/6] COPY ui` |
| 2. `# exercice 2` dans `requirements-docker.txt` | **`80.12 s`** | `[2/6] WORKDIR` | `[3/6] COPY requirements-docker.txt`, `[4/6] RUN pip install` (50,5 s), `[5/6]`, `[6/6]` |
| 3. `Dockerfile_D` + `# exercice 2` dans `maintai/predict.py` | **`75.80 s`** | `[2/6] WORKDIR`, `[3/6] COPY requirements-docker.txt` | `[4/6] COPY maintai`, `[5/6] COPY ui`, `[6/6] RUN pip install` (44,4 s) |

### Réflexion
Docker compare **l'empreinte binaire (contenu exact) du fichier**, jamais son sens sémantique : un simple commentaire `# exercice 2` dans `requirements-docker.txt` modifie son hash et invalide la couche `RUN pip install` et toutes les suivantes. Copier les bibliothèques (`1.53 s` quand le code change) avant le code évite de payer ~80 s (ou plusieurs minutes à froid) à chaque modification Python.

---

## Exercice 3 · La clé dans l'image ?

### Prédictions
Seul le **Cas 2** (`COPY . .` + `.env` retiré de `.dockerignore`) fait fuiter `.env` dans l'image : les deux garde-fous doivent céder simultanément.

### Preuves observées (valeur de clé masquée par sécurité)

| Cas | `ls -A /app` | `cat /app/.env` |
|---|---|---|
| 1. `COPY . .` + `.dockerignore` d'origine | `.dockerignore .env.example .gitignore COMPTE_RENDU.md Dockerfile README.md compose.yaml docs maintai pyproject.toml pytest.ini releve.json requirements-docker.txt requirements.txt ui web` | `cat: /app/.env: No such file or directory` (code 1) |
| 2. `COPY . .` + `.env` retiré de `.dockerignore` | `.dockerignore .env .env.example .gitignore COMPTE_RENDU.md Dockerfile README.md compose.yaml docs maintai pyproject.toml pytest.ini releve.json requirements-docker.txt requirements.txt ui web` | **`# Clé API et configuration CORS locale ...` / `MAINTAI_API_KEY=<SECRET_MASKED>`** (code 0 — **FUITE**) |
| 3. `COPY` d'origine + `.env` retiré de `.dockerignore` | `maintai requirements-docker.txt ui` | `cat: /app/.env: No such file or directory` (code 1) |

### Réflexion
La clé ne fuit que dans le **Cas 2**, lorsqu'on cumule **deux erreurs** : un `COPY . .` trop large ET l'oubli de `.env` dans `.dockerignore`. Si une telle image a été publiée sur un registre public, n'importe qui peut la télécharger et lire `.env` (même dans une couche intermédiaire si elle a existé avant un `rm`). **Supprimer l'image du registre ne suffit pas** : il faut impérativement **révoquer et régénérer immédiatement la clé API**.

---

## Exercice 4 · Le modèle change, le conteneur non

### Prédictions
Le modèle étant chargé une seule fois au démarrage dans `lifespan`, la réponse après `python -m maintai.train --model forest` restera identique tant que le conteneur `api` n'est pas redémarré ; elle changera après `docker compose restart api`.

### Preuves observées (`temperature_c=72.5, vibration_mm_s=6.1, load_pct=85.0, runtime_hours=15000`)
1. **Avant ré-entraînement (`logreg`) :** `200 {"failure_probability":0.9553,"alert":true,"threshold":0.3,"model_version":"2026-12-12T15:27:39Z"}`
2. **Après `python -m maintai.train --model forest` (sans redémarrage) :** `200 {"failure_probability":0.9553,"alert":true,"threshold":0.3,"model_version":"2026-12-12T15:27:39Z"}` (inchangé !)
3. **Après `docker compose restart api` :**
   - Durée d'indisponibilité de `/health` : **`3.6 s`**
   - Nouvelle prédiction (`forest`) : `200 {"failure_probability":0.915,"alert":true,"threshold":0.3,"model_version":"2026-12-12T15:54:14Z"}`

*(Le modèle `logreg` d'origine a ensuite été restauré.)*

### Réflexion
Dans `lifespan` (`maintai/api/main.py`), `Predictor.load(get_settings())` est exécuté **une seule fois au démarrage de l'application** et conservé en RAM (`state["predictor"]`). Cela garantit des temps de réponse très rapides (pas de lecture disque à chaque requête), mais impose en production de **redémarrer le conteneur API** (`docker compose restart api`) après chaque livraison d'un nouveau modèle dans `./models`.

---

## Exercice 5 · Une image, deux API

### Prédictions
Avec un modèle entraîné à seuil `0.97` dans `models_strict`, la probabilité prédite sur le même relevé restera identique (`0.9553`), mais `alert` passera de `true` (port `8000`, seuil `0.3`) à `false` (port `8001`, seuil `0.97`).

### Preuves observées
Service ajouté temporairement dans `compose.yaml` :
```yaml
  api_strict:
    image: maintai:0.4.0
    env_file: .env
    ports:
      - "8001:8000"
    volumes:
      - ./models_strict:/app/models:ro
```

Sortie de `docker compose ps` :
```text
NAME                             IMAGE           COMMAND                  SERVICE      CREATED         STATUS         PORTS
tp6_faris_mohamed-api-1          maintai:0.4.0   "uvicorn maintai.api…"   api          4 seconds ago   Up 3 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6_faris_mohamed-api_strict-1   maintai:0.4.0   "uvicorn maintai.api…"   api_strict   4 seconds ago   Up 3 seconds   0.0.0.0:8001->8000/tcp, [::]:8001->8000/tcp
```

Réponses sur le même relevé :
- `http://localhost:8000/v1/predict` (`api`) : `{"failure_probability":0.9553,"alert":true,"threshold":0.3,"model_version":"2026-12-12T15:54:41Z"}`
- `http://localhost:8001/v1/predict` (`api_strict`) : `{"failure_probability":0.9553,"alert":false,"threshold":0.97,"model_version":"2026-12-12T15:54:59Z"}`

### Réflexion
**Une seule image** (`maintai:0.4.0`) a été construite. Les deux conteneurs se distinguent uniquement par leur **port hôte** (`8000` vs `8001`) et le **volume monté** (`./models` vs `./models_strict`). Pour changer le seuil sans ré-entraîner le modèle, il faudrait que `Predictor.load` / `Predict` lise `get_settings().threshold` (`MAINTAI_THRESHOLD`) à la place (ou en surcharge) de `info["threshold"]` figé dans `model_info.json`.

---

## Exercice 6 · Démarré ne veut pas dire prêt

### Prédictions
Avec `curl` dans le `healthcheck`, `ui` ne démarrera pas car `curl` n'est pas installé dans `python:3.11-slim` : après `start_period` (10 s) + 5 échecs espacés de `5 s` (~30–35 s), `api` passera `unhealthy` et `docker compose up -d` échouera sur la dépendance.

### Preuves observées
1. **Avec `curl` (`test: ["CMD", "curl", "-f", "http://localhost:8000/health"]`) :**
   - `docker compose up -d` rend la main en **`30.92 s`** avec code `1` : `dependency failed to start: container tp6_faris_mohamed-api-1 is unhealthy` (`ui` reste à `Created`).
   - Message d'erreur dans `docker inspect` (`State.Health.Log`) :
     `OCI runtime exec failed: exec failed: unable to start container process: exec: "curl": executable file not found in $PATH`
2. **Correction avec `httpx` (déjà présent dans l'image) :**
   ```yaml
   test: ["CMD", "python", "-c", "import httpx; httpx.get('http://localhost:8000/health').raise_for_status()"]
   ```
   - `docker compose up -d` réussit en **`6.51 s`** (code `0`).
   - `docker compose ps -a` : `tp6_faris_mohamed-api-1` `Up 6 seconds (healthy)` et `tp6_faris_mohamed-ui-1` `Up Less than a second`.

### Réflexion
`python:3.11-slim` est une image minimale qui omet les outils réseau superflus comme `curl`. Installer `curl` (`apt-get update && apt-get install -y curl`) ajouterait une couche de plusieurs dizaines de Mo et ralentirait le build ; réutiliser `httpx` déjà présent dans l'image évite tout paquet supplémentaire. Sans `healthcheck`, si l'utilisateur ouvre `ui` pendant que `api` charge le modèle, une prédiction échoue avec « API injoignable ».

---

## Exercice 7 · Le conteneur qui s'arrête

### Prédictions
- **(a) Sans `restart` + `SIGTERM` :** le conteneur `api` s'arrête (`Exited (0)`) et `/health` ne répond plus.
- **(b) Avec `restart: unless-stopped` + `SIGTERM` :** Docker relance automatiquement `api` (`RestartCount: 1`) après une coupure de quelques secondes.
- **(c) Avec `restart: unless-stopped` + `docker compose stop api` :** l'arrêt étant volontaire (*stopped*), Docker ne le relance pas (`Exited (0)`).

### Preuves observées

| Cas | Ligne `api` de `docker compose ps -a` (après 10 s) | `/health` | Remarque |
|---|---|---|---|
| (a) sans `restart`, `SIGTERM` | `tp6_faris_mohamed-api-1 ... Exited (0) 9 seconds ago` | `ConnectTimeout timed out` | Reste arrêté |
| (b) `restart: unless-stopped`, `SIGTERM` | `tp6_faris_mohamed-api-1 ... Up 9 seconds` (`0.0.0.0:8000->8000/tcp`) | `200 {"status":"ok","model_loaded":true}` | Interruption : **`2.5 s`** · `RestartCount`: **`1`** |
| (c) `restart: unless-stopped`, `docker compose stop api` | `tp6_faris_mohamed-api-1 ... Exited (0) 10 seconds ago` | `ConnectTimeout timed out` | Reste arrêté |

### Réflexion
Dans le cas (c), la politique `unless-stopped` respecte un arrêt explicite demandé par l'administrateur (`docker compose stop`). Pendant les `2.5 s` d'interruption du cas (b) (ou les `3.6 s` de `docker compose restart api` de l'exercice 4), les requêtes envoyées par les machines ou `ui` échouent par connexion refusée (`httpx.HTTPError` / « API injoignable ») : c'est la durée d'indisponibilité d'une livraison simple sans bascule redondante.
