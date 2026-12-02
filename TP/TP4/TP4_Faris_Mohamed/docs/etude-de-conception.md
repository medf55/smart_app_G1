# Étude de conception — MaintAI

**Groupe :** G1 · **Auteur :** Faris Mohamed · **Version :** finale · **Date :** 02/12/2026

---

## 1. Contexte et utilisateurs
- **Utilisateur principal :** Technicien ou responsable de l'équipe de maintenance de l'usine.

---

## 2. Problème et décision
- **Décision prise avec le système :** Sélectionner chaque matin la liste prioritaire des machines nécessitant une inspection préventive sur site.
- **Fréquence :** Quotidienne (chaque matin à la prise de poste).
- **Coût d'une erreur :**
  - *Faux Négatif (panne non détectée) :* Arrêt complet d'une ligne de production pendant une journée entière (coût de production très lourd pour l'usine).
  - *Faux Positif (fausse alerte) :* Une heure de temps technicien consacrée à une vérification non nécessaire.

---

## 3. Approche par sous-problème

| Sous-problème | Approche | Pourquoi pas une approche plus simple |
| :--- | :--- | :--- |
| Détection du risque de panne machine | Machine Learning supervisé (Classification binaire tabulaire) | Un système à base de règles statiques (seuils if/else rigides) ne capte pas les interactions combinées et non linéaires entre température, vibration, charge moteur et heures de fonctionnement. |

---

## 4. Données

| Jeu de données | Source et licence | Volume | Données personnelles ? |
| :--- | :--- | :--- | :--- |
| `data/sensors.csv` (synthétique, même schéma que `exemple_pannes.csv`) | Relevés télémétriques de capteurs industriels (générés par `python -m maintai.dataset`) | 5 000 relevés, 4 variables continues, 1 cible binaire (`failure`) | Non (télémétrie machine exclusivement industrielle, RGPD non applicable) |

---

## 5. Métriques, baseline et critères d'acceptation
- **Baseline et son score :** Modèle prédisant systématiquement la classe majoritaire « pas de panne » (`DummyClassifier(strategy="most_frequent")`). Score sur le jeu de test MaintAI (`n_test = 1000`) : **Accuracy = 0,864**, mais **Rappel = 0,000** (incapable d'anticiper une panne).
- **Métrique principale et pourquoi :** Le **Rappel (Recall)**. Rater une panne coûte une journée d'arrêt d'usine, alors qu'une fausse alerte ne coûte qu'une heure d'inspection.
- **Critères d'acceptation quantifiés :**
  - **Métrique :** Rappel $\ge 0,75$ et Précision $\ge 0,50$ au seuil métier $\tau = 0,30$ (`MAINTAI_THRESHOLD`).
  - **Jeu de données :** Jeu de test stratifié tenu strictement à l'écart (20 %, soit 1 000 relevés).
  - **Condition :** Doit battre significativement la baseline sur le rappel (modèle retenu : **Rappel = 0,750**, **Précision = 0,622**, **Accuracy = 0,904**).

---

## 6. Architecture

Le système sépare clairement la préparation des données, l'entraînement hors-ligne, l'exposition HTTP sécurisée du modèle et ses clients (web, Streamlit et CLI autonome) :

```text
[python -m maintai.dataset] ──▶ data/sensors.csv
                                      │
                                      ▼
[python -m maintai.train] ────▶ models/ (model.joblib, model_info.json, metrics.json)
                                      │
          ┌───────────────────────────┴───────────────────────────┐
          │ (chargé une fois au démarrage via lifespan)            │ (lecture directe via MAINTAI_MODELS_DIR)
          ▼                                                       ▼
┌─────────────────────────────────────────┐             ┌──────────────────────────┐
│ API FastAPI (uvicorn, port 8000)        │             │ CLI : maintai-predict    │
│ maintai/api/main.py                     │             │ maintai/cli.py           │
│ - GET /health (public)                  │             │ (sans API, terminal)     │
│ - POST /v1/predict (X-API-Key, Pydantic)│             └──────────────────────────┘
│ - CORS : http://localhost:5500          │
└───────────▲──────────────────▲──────────┘
            │ fetch()          │ MaintaiClient (httpx)
            │ (navigateur)     │ (serveur Python, pas de CORS)
┌───────────┴──────────┐  ┌────┴──────────────────────────────────┐
│ Client Web HTML/JS   │  │ Interface Streamlit (port 8501)       │
│ web/index.html       │  │ ui/app.py                             │
│ (http.server :5500)  │  │ - Onglet Données (lit sensors.csv)    │
└──────────────────────┘  │ - Onglet Prédiction (appelle /v1/...) │
                          └───────────────────────────────────────┘
```

### Emplacement et exécution des composants
- **Package `maintai/`** (`pyproject.toml`, version `0.2.0`) : installé en mode éditable (`pip install -e .`) pour le développement ou distribué via wheel (`dist/maintai-0.2.0-py3-none-any.whl`) avec `MAINTAI_MODELS_DIR` pointant vers `models/`.
- **Serveur API** : lancé depuis le dossier du TP sur le port `8000` (`uvicorn maintai.api.main:app --env-file .env`), protégé par la clé `MAINTAI_API_KEY` (en-tête `X-API-Key`) et restreint en CORS à `MAINTAI_CORS_ORIGINS` (`http://localhost:5500`, `http://127.0.0.1:5500`).
- **Clients** :
  - `web/index.html` servi en statique sur le port `5500` (`python -m http.server 5500 -d web`).
  - `ui/app.py` exécuté par Streamlit sur le port `8501` (`streamlit run ui/app.py`).
  - `maintai-predict` exécuté directement en ligne de commande depuis n'importe quel répertoire.

---

## 7. Choix technologiques

| Outil / Technologie | Contrainte à laquelle il répond | Alternative abandonnée et pourquoi |
| :--- | :--- | :--- |
| **LogisticRegression + StandardScaler** (`scikit-learn`) | Modèle léger, rapide à entraîner et à servir (< 10 ms), probabilités calibrées pour ajuster le seuil à `0,30` et interprétable. | **Réseaux de neurones profonds / forêts massives** : plus lourds à empaqueter et sans gain justifié sur 4 variables tabulaires continues. |
| **FastAPI + Pydantic v2** | Validation stricte des bornes physiques (`SensorReading`, `extra="forbid"`), codes HTTP REST explicites (`401`, `422`, `503`) et documentation OpenAPI `/docs` générée automatiquement. | **Flask nu** : oblige à écrire manuellement la validation de schéma, la sérialisation JSON et la documentation Swagger. |
| **Clé API dans l'en-tête `X-API-Key` + `.env` + `secrets.compare_digest`** | Sécuriser `/v1/predict` sans exposer de secret dans les URLs/logs ni dans Git, tout en bloquant les attaques temporelles. | **Clé en paramètre d'URL ou en dur dans le code** : fuite immédiate dans les journaux HTTP, l'historique navigateur et le dépôt GitHub. |
| **Streamlit** (`ui/app.py`) | Offrir une interface exploratoire (« Données ») et prédictive (« Prédiction ») aux techniciens en pur Python et en une séance. | **Application frontend React/Vue complète** : coût de développement et complexité de build disproportionnés pour un outil interne. |
| **`pyproject.toml` + `setuptools` (wheel `.whl`)** | Transformer le code en package installable fournissant la commande CLI `maintai-predict` et séparant le code des modèles binaires. | **Copie manuelle de dossiers + scripts `PYTHONPATH`** : fragile dès qu'on exécute une commande hors de la racine du projet. |
| **`pytest` + `ruff`** | Automatiser la non-régression (données, entraînement, API, sécurité, client, UI, CLI, packaging : 27 tests) et la qualité statique du code. | **Tests manuels uniquement dans `/docs`** : lents, non reproductibles et risqués lors des refactorings. |

---

## 8. Risques, éthique et confidentialité
- **Gestion des secrets :** La clé `MAINTAI_API_KEY` est stockée exclusivement dans le fichier local `.env` (exclu par `.gitignore`). Seul `.env.example` (avec une valeur factice) est versionné. En cas de fuite dans un commit, la clé doit être immédiatement révoquée et renouvelée.
- **Coût d'une erreur et destinataire :**
  - Un **faux négatif** (panne non signalée) expose l'entreprise industrielle à un arrêt non planifié d'une ligne de production sur une journée entière et à un risque matériel/sécurité pour l'atelier.
  - Un **faux positif** entraîne environ 1 heure d'inspection préventive inutile par un technicien de maintenance. Ce coût asymétrique justifie le choix d'un seuil d'alerte abaissé à `0,30` plutôt que `0,50`.
- **Données personnelles :** Le jeu de données ne contient que des grandeurs physiques anonymes de machines (`temperature_c`, `vibration_mm_s`, `load_pct`, `runtime_hours`, `failure`). Aucune donnée personnelle d'opérateur ou d'employé n'est collectée ni traitée.
- **Place de la décision humaine :** Le système est strictement un **outil d'aide à la décision**. L'alerte (`alert: true`) signale une priorité d'inspection, mais la décision d'arrêter ou de démonter une machine appartient toujours au technicien ou au responsable de maintenance après contrôle visuel et instrumental sur site.

---

## 9. Limites et hors périmètre

### Ce que le système ne fait pas encore
- **Données synthétiques :** Le modèle actuel est entraîné sur des données simulées (`make_dataset`) et devra être ré-entraîné sur des relevés historiques réels avant toute mise en exploitation.
- **Absence de suivi de dérive et de rotation de clés :** Pas encore de détection automatique de *data drift* en production, ni de support multi-clés pour effectuer une rotation de `MAINTAI_API_KEY` sans coupure de service.
- **Livraison multi-artefacts manuelle :** Le wheel ne contient pas `models/`, ce qui impose de synchroniser manuellement `MAINTAI_MODELS_DIR` et les versions exactes de `requirements.txt` (en attendant DVC/MLflow et Docker).

### Hors périmètre (ce que le système ne fera pas)
- **Pilotage automatique des machines :** MaintAI ne déclenche jamais l'arrêt électrique ou mécanique d'un équipement industriel (aucune commande vers les automates/PLC).
- **Prédiction de durée de vie résiduelle (RUL) ou diagnostic détaillé :** Le modèle prédit uniquement une probabilité globale de panne imminente à partir d'un relevé instantané, sans estimer le nombre d'heures restantes ni identifier la pièce exacte défaillante.
- **Gestion multi-utilisateurs / RBAC complète :** L'authentification repose sur une clé applicative partagée (`X-API-Key`) et non sur des comptes nominatifs avec gestion fine de rôles.
