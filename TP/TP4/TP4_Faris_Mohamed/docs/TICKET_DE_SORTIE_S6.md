# Ticket de sortie · Séance 6

**Nom :** Faris Mohamed · **Groupe :** G1  
**Date :** 02/12/2026

---

### 1. Pourquoi la page Streamlit n’est-elle pas bloquée par CORS ?
Dans l'architecture Streamlit, le navigateur de l'utilisateur communique uniquement avec le serveur Streamlit (sur `http://localhost:8501`). La requête `POST /v1/predict` vers l'API FastAPI (`http://localhost:8000`) est émise côté serveur par Python (`httpx` dans `MaintaiClient`), et non par du JavaScript exécuté dans le navigateur. Or la politique CORS (*Same-Origin Policy*) n'est appliquée que par les navigateurs web ; les échanges serveur-à-serveur n'y sont pas soumis.

---

### 2. `pip install -e .` ou le wheel : lequel pour développer, lequel pour livrer ?
- **Pour développer :** `pip install -e .` (installation éditable), qui pointe directement vers le code source du dossier de travail afin que chaque modification soit immédiatement active sans réinstaller.
- **Pour livrer :** le **wheel** (`dist/maintai-0.2.0-py3-none-any.whl`), archive autonome contenant une copie figée du package installable sur un environnement cible neuf sans dépendre du dépôt Git.

---

### 3. Qu’est-ce qui n’est pas dans le wheel, et que faut-il livrer avec ?
Le wheel contient uniquement le code Python du dossier `maintai/` (ni les modèles dans `models/`, ni les données `data/`, ni `tests/`, ni `ui/`).  
Pour livrer et exécuter le modèle en production, il faut donc fournir **trois éléments** ensemble :
1. le **code** (le fichier `.whl`),
2. les **artefacts du modèle** (`models/model.joblib`, `models/model_info.json`, `models/metrics.json`, pointés via `MAINTAI_MODELS_DIR`),
3. les **versions exactes** des dépendances (`requirements.txt`, notamment `scikit-learn==1.8.0`) pour relire le modèle sans `InconsistentVersionWarning` ni incompatibilité.

---

### 4. Qu’est-ce qui reste flou pour vous ?
La gestion industrielle du couplage entre une version précise du package applicatif (`.whl`) et l'évolution continue des fichiers binaires du modèle (`model.joblib`) lors des ré-entraînements successifs en production.
