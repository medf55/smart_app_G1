# ADR 006 : déploiement de l'image et du modèle

Date : 16/12/2026 · Auteur : BENEBBOU Ahmed

## Contexte
MaintAI doit tourner sur un PC de l'atelier qui n'a que Docker. Il faut pouvoir changer de version, et surtout revenir vite à la précédente si la nouvelle ne marche pas.

## Options étudiées
1. Cloner le dépôt et construire l'image sur place : pas de registre, mais il faut Git, plusieurs minutes de build, et rien ne garantit d'obtenir l'image qui a été testée.
2. Image publiée sur ghcr.io par la CI, modèle dans l'artefact de la CI : on déploie exactement ce qui a été testé, mais le modèle se copie à la main.
3. Image qui contient aussi le modèle : une seule chose à livrer, mais chaque entraînement demande une nouvelle image (écarté dans l'ADR 005).

## Décision
Option 2. La version de l'image se choisit dans `.env` (`MAINTAI_IMAGE`), avec un tag précis (`v0.5.0`), jamais `latest`.

## Conséquences
- Retour arrière : remettre l'ancien tag dans `.env`, puis `docker compose up -d`. L'ancienne image est encore sur le PC, il n'y a rien à télécharger.
- Le retour arrière ne concerne que le code : il faut garder aussi l'ancien dossier `models/` si le modèle a changé.
- Un artefact GitHub expire (90 jours par défaut) : conserver ailleurs le modèle en service.
- Si le paquet ghcr.io est privé, le PC de déploiement doit se connecter avec un jeton en lecture.
