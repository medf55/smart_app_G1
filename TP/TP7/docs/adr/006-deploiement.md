# ADR 006 : déployer MaintAI par une image publiée sur ghcr.io et un modèle venu de l'artefact du run

Date : 16/12/2026 · Auteurs : Salaheddine El Assassi, [À compléter]

## Contexte
Le PC de déploiement n'a ni Python, ni le code source, et la version en service doit être une version testée, qu'on peut remplacer par la précédente en une minute. Il faut donc décider comment l'image et le modèle arrivent sur ce PC, et comment revenir en arrière.

## Options étudiées
1. Construire l'image sur le PC de déploiement (`docker compose up --build` à partir du code) : simple, sans registre ; mais il faut le code source sur ce PC, et l'image construite n'est pas celle que la CI a testée.
2. Publier l'image sur ghcr.io par la CI, pour chaque tag `v*`, et la télécharger sur le PC de déploiement : l'image déployée est exactement celle construite après des tests verts, et chaque version garde un nom (`v0.5.0`, `v0.5.1`) ; mais il faut un registre, et le paquet doit être public (ou le PC doit se connecter à ghcr.io).
3. Mettre le modèle dans l'image : un seul élément à livrer ; mais l'image grossit, et changer de modèle oblige à reconstruire et republier l'image.

## Décision
Option 2. Un tag `v*` déclenche la publication de l'image sur ghcr.io, seulement si le job `test` est vert (`needs: test`). Le modèle n'est pas dans l'image : il vient de l'artefact `maintai-modele` du même run, dézippé à côté de `compose.yaml`, et il est monté en lecture seule (`./models:/app/models:ro`). La version en service est une seule ligne du `.env` : `MAINTAI_IMAGE`. Pour revenir en arrière, on remet l'ancienne version dans cette ligne, puis `docker compose up -d`.

Raison principale : la version en service est toujours une version testée par la CI, et le retour arrière se fait en changeant une ligne, sans reconstruire.

## Conséquences
- Facilité : le PC de déploiement n'a besoin que de Docker, de `compose.yaml`, d'un `.env` et du dossier `models/`. Le retour arrière est rapide : une ligne du `.env`, puis `docker compose up -d`.
- Difficulté : le modèle et l'image arrivent par deux chemins différents. Il faut prendre l'artefact du **même** run que l'image, sinon l'API peut tourner avec un modèle qui ne correspond pas au code.
- Difficulté : le paquet doit être rendu public sur ghcr.io par le propriétaire du dépôt ; sinon `docker pull` répond « unauthorized ».
- Difficulté : le `.env` et le dossier `models/` sont copiés à la main sur le PC de déploiement ; une erreur d'emplacement donne `"model_loaded": false`.
- À surveiller : `/health` (`model_loaded: true`) après chaque mise à jour ; la version affichée dans `/docs` ; la dérive avec `docker compose exec api python -m maintai.drift`. Un artefact GitHub n'est gardé qu'un temps limité : il faut conserver le modèle des versions qu'on pourrait vouloir remettre en service.
