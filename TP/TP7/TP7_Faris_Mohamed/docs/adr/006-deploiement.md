# ADR 006 : Stratégie de déploiement et de retour arrière

Date : 02/01/2027 · Auteur : Faris Mohamed (Groupe G1)

## Contexte
MaintAI doit pouvoir être déployé sur une machine cible sans y installer Python ni copier le code source, tout en garantissant que chaque version mise en service a passé la CI et qu'un retour arrière reste rapide et sûr.

## Options étudiées
1. **Cloner le dépôt et lancer `uvicorn` / `docker compose build` sur le serveur** : simple à improviser, mais impose Git/code source sur le serveur, expose à des builds divergents et ralentit le retour arrière.
2. **Image versionnée publiée sur GHCR + `deploy/compose.yaml` (sans `build`)** : GitHub Actions vérifie le code, construit et publie `ghcr.io/<owner>/maintai:<tag>` sur tag `v*` ; le serveur ne contient que Docker, `deploy/compose.yaml`, `.env`, `models/` et `data/`.
3. **Orchestrateur Kubernetes / Kubeflow ou Azure ML** : très puissant pour de nombreux modèles et équipes, mais surdimensionné (coût, complexité Ops) pour une seule API tabulaire d'une petite équipe.

## Décision
Nous retenons **l'option 2** : publication de l'image Docker sur `ghcr.io` via GitHub Actions uniquement sur tag `v*` (avec `secrets.GITHUB_TOKEN` et `needs: test`), et déploiement via `deploy/compose.yaml` paramétré par `MAINTAI_IMAGE` dans `.env`, avec montage en lecture seule de `./models` et `./data` et persistance de `./logs`.

## Conséquences
- **Facilite :** les déploiements reproductibles, la séparation entre CI et serveur cible, et le retour arrière en changeant une seule ligne (`MAINTAI_IMAGE`) dans `.env` puis `docker compose up -d`.
- **Rend plus difficile :** la mise à jour manuelle rapide sans passer par un tag Git et la CI ; il faut aussi gérer la cohérence entre version d'image et format de `models/model.joblib`.
- **À surveiller :** les journaux `logs/predictions.jsonl`, les erreurs `5xx` via `GET /stats` et la dérive des entrées via `python -m maintai.drift`.
