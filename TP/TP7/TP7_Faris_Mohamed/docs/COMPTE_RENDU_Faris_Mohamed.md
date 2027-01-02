# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G1 · **Auteur :** Faris Mohamed · **Date :** 02/01/2027

> Dossier personnel : `TP/TP7/TP7_Faris_Mohamed/` (branche `tp7-faris`, tag `tp7-faris`).
> Toutes les mesures ci-dessous proviennent d'exécutions réelles en local (Windows 11, Python 3.13.6).

---

## 1. Mise en place (dans `TP/TP7/TP7_Faris_Mohamed`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml` (avec `defaults.run.working-directory: TP/TP7/TP7_Faris_Mohamed`). Le dossier `.github/` présent dans le starter a été supprimé du sous-dossier TP7 pour ne conserver que le workflow à la racine du dépôt.

Dernière ligne de `python -m pytest` après la mise en place (avant le code du sprint 2 ; `maintai` était encore installé en version `0.4.0` depuis TP6 avant la réinstallation éditable `pip install --no-deps -e .`) :

```
6 failed, 44 passed, 4 warnings in 32.97s
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `.github/workflows/ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP/TP7/TP7_Faris_Mohamed

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP/TP7/TP7_Faris_Mohamed/requirements.txt
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            TP/TP7/TP7_Faris_Mohamed/models/
            TP/TP7/TP7_Faris_Mohamed/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Validation locale via `tests/test_ci.py` (6/6 tests verts) et `python -m pytest` final après sprint 2 :

```
50 passed, 4 warnings in 35.15s
```

`ruff check maintai tests ui` :

```
All checks passed!
```

Note : le workflow est poussé sur la branche `tp7-faris` et fusionné sur `main` sans ouverture manuelle de pull request depuis l'interface web GitHub (pas de CLI `gh` installé sur ce poste). Les vérifications statiques de `test_ci.py` confirment les déclencheurs, `working-directory`, `needs: test`, les permissions `packages: write`, la condition `refs/tags/v` et l'usage de `secrets.GITHUB_TOKEN`.

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet Actions ne montre aucun workflow et aucun run, car GitHub Actions ne lit que les fichiers YAML situés dans `.github/workflows/` à la **racine** du dépôt Git.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Parce qu'une CI rouge signifie que le lint, la construction ou au moins un test échoue : fusionner ce code casserait la branche `main` pour toute l'équipe et risquerait de déployer une régression en production.

## 3. Sprint 2 : surveiller

Implémentation dans `maintai/api/main.py` (`log_requests` + appel à `log_prediction` dans `predict`) et dans `maintai/drift.py` (`mean_shift`).

Trois lignes du journal de l'API (lancement local avec `uvicorn maintai.api.main:app --host 127.0.0.1 --port 8000` et `MAINTAI_API_KEY=demo123`) :

```
2027-01-02 13:58:27,918 INFO GET /health 200 19.1 ms
2027-01-02 13:58:34,219 INFO POST /v1/predict 200 28.0 ms
2027-01-02 13:58:34,235 INFO POST /v1/predict 200 12.6 ms
```

Réponse de `GET /stats` après les 50 premiers relevés normaux (plus le `GET /health` initial) :

```json
{
  "requests": 51,
  "errors": 0,
  "mean_latency_ms": 12.1,
  "by_status": {
    "200": 51
  }
}
```

Réponse de `GET /stats` en fin de campagne (150 prédictions + `/health` + `/stats`) :

```json
{
  "requests": 152,
  "errors": 0,
  "mean_latency_ms": 8.9,
  "by_status": {
    "200": 152
  }
}
```

Résultats de `python -m maintai.drift` :

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| 50 normaux | `python -m maintai.simulate --key demo123` | `temperature_c 0.02 ok`, `vibration_mm_s 0.06 ok`, `load_pct 0.02 ok`, `runtime_hours 0.12 ok` — Pas de dérive. | `0` |
| 50 normaux + 50 plus chauds (`+15 °C`, cumulés) | `python -m maintai.simulate --key demo123 --hotter 15 --seed 2` | `temperature_c 0.76 DÉRIVE`, `vibration_mm_s 0.03 ok`, `load_pct 0.04 ok`, `runtime_hours 0.13 ok` | `1` |
| 50 plus chauds uniquement (`+15 °C`, `logs/` réinitialisé) | `python -m maintai.simulate --key demo123 --hotter 15 --seed 2` | `temperature_c 1.54 DÉRIVE`, `vibration_mm_s 0.01 ok`, `load_pct 0.06 ok`, `runtime_hours 0.14 ok` | `1` |

Alertes retournées : `10 alertes` sur les 50 relevés normaux contre `19 alertes` sur les 50 relevés `+15 °C`.

## 4. Sprint 3 : publier et déployer

Le fichier `deploy/compose.yaml` (vérifié par `test_deploy_compose_pulls_the_published_image`) est configuré pour télécharger `${MAINTAI_IMAGE}` sans section `build`, monter `./models:/app/models:ro` et `./data:/app/data:ro`, persister `./logs:/app/logs`, et lire les secrets depuis `.env`.

**Limite honnête de cette exécution :** la publication effective sur `ghcr.io` (visibilité du paquet et push déclenché par un tag `v0.5.0`/`v0.5.1` sur GitHub Actions) et l'accès depuis un second PC du réseau local n'ont pas été exécutés ici (travail réalisé en local sur un seul poste, sans CLI `gh` ni second PC). La configuration complète du workflow de publication et de `deploy/compose.yaml` est validée automatiquement par `tests/test_ci.py`.

Pourquoi l'écart de `temperature_c` est-il plus grand sur des relevés uniquement chauds que lorsque les relevés normaux sont déjà dans le journal ?

Parce que `mean_shift` calcule la moyenne sur tout `logs/predictions.jsonl`. Avec 50 relevés normaux + 50 relevés à `+15 °C`, la hausse moyenne est diluée par deux (`+7,5 °C`, soit un écart mesuré de `0.76 σ`). Avec uniquement les 50 relevés à `+15 °C`, l'écart monte à `1.54 σ` (proche des `1.5 σ` théoriques pour `σ ≈ 10 °C`).

Principe de mise à jour puis retour arrière (`deploy/compose.yaml`) :

- Version 1 : `MAINTAI_IMAGE=ghcr.io/medf55/maintai:v0.5.0` puis `docker compose up -d`
- Version 2 : `MAINTAI_IMAGE=ghcr.io/medf55/maintai:v0.5.1` puis `docker compose up -d`
- Retour arrière : remettre `MAINTAI_IMAGE=ghcr.io/medf55/maintai:v0.5.0` dans `.env` puis `docker compose up -d` (sans reconstruire l'image).

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

- **Présent :** Docker / Docker Compose, `deploy/compose.yaml`, `.env` (contenant `MAINTAI_API_KEY` et `MAINTAI_IMAGE`), les artefacts `models/` et `data/` (téléchargés depuis la CI) et le dossier `logs/`.
- **Absent :** le code source Python, Git, `requirements.txt`, les tests et l'environnement virtuel `.venv`.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | PC local, runner GitHub Actions gratuit et un serveur Docker simple | Cluster Kubernetes (cloud ou sur site) | Cloud Microsoft Azure (service managé) |
| Ce qu'il faut installer ou payer | Outils open source gratuits ; coût nul ou très faible | Cluster K8s, maîtrise Ops, ressources CPU/GPU et maintenance continues | Abonnement cloud, facturation au calcul, au stockage et aux endpoints |
| Suivi des expériences | MLflow local (`mlflow.db`, `mlruns/`) | MLflow intégré ou Kubeflow Pipelines / Metadata | MLflow intégré + workspace Azure ML Studio |
| Pipeline d'entraînement planifié | Workflow GitHub Actions (manuel, push ou `schedule` cron) | Pipelines DAG natifs Kubeflow orchestrés sur K8s | Pipelines managés et déclencheurs planifiés intégrés |
| Mise en service du modèle | Image Docker publiée sur GHCR et lancée via Compose | KServe (autoscaling, canary, GPU) | Managed Online / Batch Endpoints avec déploiement bleu/vert |
| Surveillance | Journal structuré, `/stats`, script `maintai.drift` | Prometheus/Grafana, Evidently ou intégrations KServe | Monitoring intégré (dérive des données, latence, erreurs, alertes) |
| Quand ça vaut la complexité | Petite équipe, un modèle tabulaire léger, déploiement sur une machine | Plusieurs équipes ML, nombreux modèles, cluster K8s déjà en place | Contexte entreprise avec budget cloud, gouvernance IAM/RGPD et GPU managés |

**Recommandation pour MaintAI :** aujourd'hui, notre chaîne MLflow + DVC + Docker + GitHub Actions est largement suffisante : elle est gratuite, lisible, reproductible et couvre le besoin d'une équipe de 4 personnes. Nous changerions d'avis vers une plateforme managée (type Azure ML) ou Kubernetes/Kubeflow si nous devions gérer des dizaines de modèles critiques, une forte charge avec autoscaling, des entraînements GPU réguliers ou des exigences strictes de gouvernance et de haute disponibilité multi-sites.

## 6. Décision : l'ADR 006

Dans [docs/adr/006-deploiement.md](docs/adr/006-deploiement.md) : l'image applicative est construite par GitHub Actions, publiée sur `ghcr.io` uniquement sur tag `v*`, et déployée avec `deploy/compose.yaml` qui monte `models/` et `data/` en lecture seule. En cas d'incident, le retour arrière consiste à changer `MAINTAI_IMAGE` dans `.env` vers le tag précédent et à relancer `docker compose up -d`.

## 7. Questions de compréhension

1. **Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?**
   Elle vérifie automatiquement sur un environnement Linux propre que le style (`ruff`), l'entraînement, les tests unitaires/d'intégration (`pytest`) et la construction de l'image Docker passent. Elle ne vérifie pas la qualité métier en conditions réelles, les dérives de données futures, ni le comportement réseau réel sur le serveur de déploiement.
2. **Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?**
   Pour éviter d'inonder le registre GHCR d'images intermédiaires instables et pour associer chaque version publiée (`v0.5.0`, `v0.5.1`) à un jalon précis, identifié et utilisable pour un retour arrière fiable.
3. **Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?**
   Il est fourni temporairement et automatiquement par GitHub Actions via `secrets.GITHUB_TOKEN`, dont les droits d'écriture sont explicitement accordés au job `image` par `permissions: packages: write`.
4. **`/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?**
   Le **3e niveau** (surveillance du modèle / des données) via `logs/predictions.jsonl` et `python -m maintai.drift` : le service répond `200 OK`, mais la distribution des entrées (ou la calibration des sorties) a dérivé par rapport à l'entraînement.

## 8. Le rendu Git

- Branche : `tp7-faris` (fusionnée sur `main`)
- Tag : `tp7-faris`
- Dossier : `TP/TP7/TP7_Faris_Mohamed/` (sans modifier `TP/TP7/TP7_Benebbou_Ahmed/`)
- Audit avant commit : ni `.env`, ni `models/`, ni `logs/`, ni `data/*.csv`, ni `mlflow.db` ne sont indexés.

## 9. Ce qui reste flou

- L'automatisation d'un réentraînement déclenché lorsqu'un job cron exécute `python -m maintai.drift` et reçoit le code de sortie `1`.
- La gestion de la visibilité et de la rotation des tokens pour un registre privé GHCR en production.
