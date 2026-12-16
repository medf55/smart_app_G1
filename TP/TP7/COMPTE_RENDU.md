# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G1 (5IIR, EMSI)  ·  **Membres :** Salaheddine El Assassi, **[À compléter]**  ·  **Date :** 16/12/2026

Cours : Développement et déploiement d'applications intelligentes, séance 9.
Projet : MaintAI, prédiction de panne de machines à partir de relevés de capteurs.

- Dépôt : https://github.com/medf55/smart_app_G1
- Branche : `tp7` · Pull request : https://github.com/medf55/smart_app_G1/pull/3

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`, à la racine du dépôt. Le projet lui-même est dans `TP/TP7`. GitHub ne lit les workflows qu'à la racine : j'ai donc déplacé le dossier `.github` du starter depuis `TP/TP7` vers la racine.

Dernière ligne de `python -m pytest` après la mise en place :

```
=============== 10 failed, 40 passed, 4 warnings in 48.37s ================
```

Le polycopié annonce `8 failed, 42 passed`. J'avais 2 échecs en plus, dans `tests/test_package.py`. J'avais tapé `pip install -e` sans le point, donc le package `maintai` n'était pas installé (`No package metadata was found for maintai`). Après `pip install -e .`, ces deux tests passent, et il reste les 8 échecs attendus : 3 dans `test_ci.py` (sprint 1) et 5 dans `test_monitoring.py` (sprint 2).

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP/TP7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP/TP7/requirements.txt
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
            TP/TP7/models/
            TP/TP7/data/sensors.csv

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

Le premier run de la pull request (commit `4bfb4f8`) :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/medf55/smart_app_G1/actions/runs/49850842274 |
| durée | 1 min 11 s (job `test`) |
| étape en échec | `python -m pytest` |
| étapes et job « skipped » | étapes `upload-artifact` et `Post setup-python` ; le job `image` entier |
| tests en échec (journal de l'étape rouge) | 5 failed, 45 passed, tous dans `tests/test_monitoring.py` |

Ce run rouge était attendu : le code de surveillance du sprint 2 n'était pas encore écrit. Le job `image` est skipped à cause de `needs: test` : on ne construit pas l'image d'un code dont les tests échouent.

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

Il ne montre aucun run. GitHub ne lit les workflows que dans `.github/workflows/` à la racine du dépôt. Un fichier placé ailleurs est ignoré. Rien n'est testé, et aucune erreur ne s'affiche.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Un run rouge veut dire qu'au moins une étape a échoué : le style, l'entraînement ou un test. Si on fusionne, `main` contient du code cassé, et tout le monde part de ce code cassé. Le but de la CI est justement que `main` passe toujours les tests. Le bouton « No conflicts with base branch » dit seulement que Git sait fusionner les fichiers. Il ne dit rien sur les tests.

## 3. Sprint 2 : surveiller

Code ajouté :

- `maintai/api/main.py`, middleware `log_requests` : je mesure la durée de chaque requête avec `time.perf_counter()`, je l'ajoute aux compteurs avec `stats.record`, puis j'écris une ligne de journal avec `logger.info` (méthode, chemin, code, durée en ms).
- `maintai/api/main.py`, route `predict` : appel à `log_prediction`, qui ajoute chaque prédiction dans `logs/predictions.jsonl` (le relevé, la probabilité de panne et l'alerte).
- `maintai/drift.py`, fonction `mean_shift` :

```python
return abs(current.mean() - reference.mean()) / reference.std()
```

Problème rencontré : `ruff` refusait deux commentaires `# noqa: F401` du starter, devenus inutiles une fois les imports utilisés (règle RUF100). Je les ai retirés avant le push.

Trois lignes de `docker compose logs api` :

```
api-1  | 2026-12-16 17:27:18,754 INFO POST /v1/predict 200 45.2 ms
api-1  | 2026-12-16 17:27:18,803 INFO POST /v1/predict 200 46.1 ms
api-1  | 2026-12-16 17:27:18,852 INFO POST /v1/predict 200 46.7 ms
```

Réponse de `GET /stats` après vos essais :

```
{"requests":101,"errors":0,"mean_latency_ms":48.6,"by_status":{"200":101}}
```

Dérive (seuil 0,5 écart-type, référence de 5000 relevés d'entraînement) :

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux (50 relevés, 10 alertes) | `simulate --key ...` | temperature_c 0.02, vibration_mm_s 0.06, load_pct 0.02, runtime_hours 0.12 : pas de dérive | 0 |
| puis plus chauds (50 relevés, 19 alertes) | `simulate --key ... --hotter 15 --seed 2` | sur les 100 relevés : temperature_c **0.76 DÉRIVE**, vibration_mm_s 0.03, load_pct 0.04, runtime_hours 0.13 | 1 |

Explication : +15 °C vaut environ 1,5 écart-type, car σ = 10 °C. Mais le journal mélange 50 relevés normaux et 50 relevés chauds. La moyenne des relevés reçus n'augmente donc que d'environ 7,5 °C, et l'écart est à peu près divisé par deux. Seule `temperature_c` dérive, car `--hotter` ne change que la température.

Le run de la pull request après le sprint 2 : lien, durée, résultat.

- Lien : https://github.com/medf55/smart_app_G1/actions/runs/49857941552 (commit `f8bf103`)
- Durée totale : 2 min 53 s (job `test` 1 min 32 s, job `image` 1 min 10 s)
- Résultat : **vert**. Le job `image` construit maintenant l'image Docker. L'étape « Publier l'image » est skipped, car ce run ne vient pas d'un tag `v*`.
- En local : 50 tests passés.

Sur mon PC (`docker compose up -d --build`), deux conteneurs tournent : `tp7-api-1` (port 8000) et `tp7-ui-1` (port 8501), avec l'image `maintai:0.5.0`. `GET /health` répond :

```
{"status":"ok","model_loaded":true}
```

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/…/maintai:…   [À compléter]
```

Sur le PC de déploiement (prénom du membre : **[À compléter]**), sortie de `docker compose ps` :

```
[À compléter]
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` **[À compléter]** | **[À compléter]** |
| l'interface Streamlit | `http://<IP>:8501` **[À compléter]** | **[À compléter]** |
| `simulate --url ... --hotter 15` | **[À compléter]** | **[À compléter]** |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
[À compléter]
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Sur le PC de déploiement, le journal ne contient que les relevés chauds envoyés avec `--hotter 15`. Au sprint 2, sur mon PC, le journal mélangeait 50 relevés normaux et 50 relevés chauds, ce qui diluait l'écart. Ici, rien ne dilue : l'écart doit être proche de 1,5 écart-type.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | **[À compléter]** | **[À compléter]** | **[À compléter]** |
| version 2 | **[À compléter]** | **[À compléter]** | **[À compléter]** |
| retour arrière | **[À compléter]** | **[À compléter]** | **[À compléter]** |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, le fichier `compose.yaml` du dossier `deploy`, un `.env` écrit à la main (avec `MAINTAI_IMAGE` et la clé API), et les dossiers `models/` et `data/` de l'artefact `maintai-modele`. Il n'y a ni Python, ni le code source : l'image contient déjà le code, et elle est téléchargée depuis ghcr.io au lieu d'être construite.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | Nos PC, les machines prêtées par GitHub pour la CI, et le PC de déploiement | Sur un cluster Kubernetes (dans le cloud ou sur nos propres serveurs) | Dans le cloud de Microsoft (Azure) |
| Ce qu'il faut installer ou payer | Des outils gratuits et open source ; un compte GitHub. Peu de chose à installer | Logiciel gratuit, mais il faut un cluster Kubernetes et des personnes capables de l'administrer | Un abonnement Azure : on paie le calcul et le stockage utilisés. Peu de chose à installer |
| Suivi des expériences | MLflow : paramètres, métriques et modèles de chaque entraînement ; DVC pour versionner les données | Suivi des runs et des artefacts dans Kubeflow Pipelines | Suivi intégré, compatible avec MLflow |
| Pipeline d'entraînement planifié | Pas de planification aujourd'hui : on entraîne à la main ou dans la CI à chaque push (on pourrait ajouter un déclenchement planifié dans Actions) | Pipelines en étapes, avec des exécutions récurrentes | Pipelines avec des planifications intégrées |
| Mise en service du modèle | Image Docker publiée sur ghcr.io par un tag, puis `docker compose up` sur un PC | Service du modèle sur le cluster (par exemple avec KServe), avec mise à l'échelle | Points de terminaison gérés par Azure : déploiement et mise à l'échelle sans gérer de serveur |
| Surveillance | Ce qu'on a codé : `/health`, `/stats`, le journal des requêtes, `predictions.jsonl` et `drift.py` lancé à la main | Pas tout intégré : on ajoute souvent des outils comme Prometheus et Grafana | Surveillance des modèles et de la dérive des données proposée par la plateforme |
| Quand ça vaut la complexité | Petite équipe, un ou quelques modèles, faible trafic, budget nul | Beaucoup de modèles et d'entraînements, une équipe qui sait déjà gérer Kubernetes, besoin de rester sur ses propres serveurs | Entreprise déjà sur Azure, besoin d'un service géré, de sécurité et de conformité, sans équipe pour gérer l'infrastructure |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Je recommande de garder notre chaîne. MaintAI a un seul modèle, une petite équipe et peu de trafic. Notre chaîne est gratuite, on la comprend en entier, et elle donne déjà les trois garanties du chef de projet : des tests à chaque push, la détection de la dérive, et un retour arrière en une minute.

Je changerais d'avis dans ces cas :
- s'il faut réentraîner souvent et automatiquement, pour beaucoup de machines ou beaucoup de modèles ;
- si le trafic demande plusieurs copies de l'API et une mise à l'échelle automatique ;
- si l'entreprise utilise déjà Azure (alors Azure ML), ou possède déjà un cluster Kubernetes et une équipe pour le gérer (alors Kubeflow).

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumé en deux phrases :

Un tag `v*` fait publier l'image sur ghcr.io par la CI, et le modèle arrive sur le PC de déploiement par l'artefact `maintai-modele` du même run, dézippé à côté de `compose.yaml`. Pour revenir en arrière, on remet l'ancienne version dans `MAINTAI_IMAGE` (fichier `.env`), puis on relance `docker compose up -d`.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?

   Elle vérifie, sur une machine Linux neuve, que le code du dépôt s'installe, respecte le style (`ruff`), peut produire les données et le modèle, passe les 50 tests, et que l'image Docker se construit. Elle ne vérifie pas ce que les tests ne couvrent pas. Elle ne vérifie pas que l'image fonctionne vraiment une fois lancée, ni que le déploiement marche sur un autre PC, ni que le modèle reste bon sur les vraies données des machines.

2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?

   Un tag marque une version choisie et testée, avec un nom clair (`v0.5.0`). Si on publiait à chaque push, le registre serait rempli d'images sans nom stable, et on ne saurait plus laquelle déployer. Avec les tags, on sait quelle version tourne, et on peut revenir à la précédente.

3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?

   De `secrets.GITHUB_TOKEN`. GitHub crée ce jeton automatiquement pour chaque job et le supprime à la fin. Ses droits sont ceux de `permissions` : ici, lire le code (`contents: read`) et publier des paquets (`packages: write`). Aucun mot de passe n'est écrit dans le dépôt.

4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?

   Le niveau modèle. Le niveau service (`/health`) dit seulement que l'API répond et que le modèle est chargé. Le niveau requêtes (journal, `/stats`) montre des codes 200 et des durées normales. Le niveau modèle (`predictions.jsonl` et `drift.py`) peut montrer que les données reçues ne ressemblent plus aux données d'entraînement, ce qui est souvent la cause de prédictions fausses. Attention : la dérive surveille les **entrées**. Elle ne mesure pas directement la justesse des prédictions. Pour cela, il faudrait comparer les prédictions avec les vraies pannes observées ensuite.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/medf55/smart_app_G1/pull/3
- La CI est verte sur la pull request : **oui**
- Le tag `tp7` existe sur GitHub : **non**, pas encore
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? **non**, ils sont ignorés par le `.gitignore`

## 9. Ce qui reste flou

**[À compléter]**
