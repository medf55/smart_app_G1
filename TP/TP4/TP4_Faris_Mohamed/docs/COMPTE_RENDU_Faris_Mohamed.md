# Compte rendu · TP4 : MaintAI devient un package Python

**Groupe :** G1  ·  **Membres :** Faris Mohamed  ·  **Date :** 02/12/2026

> Ce fichier consigne les résultats, mesures et analyses de la Séance 6 (TP4).
> Les sorties de commandes et de tests proviennent d'exécutions réelles dans `TP/TP4/TP4_Faris_Mohamed` et dans l'environnement isolé `%TEMP%\essai`.

---

## 1. Mise en place (dans `TP/TP4`, avec son propre `.venv`)

Dernière ligne de `python -m pytest` juste après `pip install -r requirements.txt` :

```text
================== 2 failed, 25 passed, 1 warning in 40.32s ===================
```

Quels sont les deux tests qui échouent, et pourquoi ?

Les deux échecs proviennent de `tests/test_package.py` :
1. `test_installed_version_matches_the_code` lève `importlib.metadata.PackageNotFoundError: No package metadata was found for maintai`.
2. `test_command_is_declared` échoue sur `assert "maintai-predict" in noms` (`entry_points(group="console_scripts")`).

Le code `maintai` est trouvé dans `sys.path` grâce à `pythonpath = .` dans `pytest.ini`, mais le projet n'a pas encore été installé comme package Python dans `.venv` (`pip install -e .`), donc ses métadonnées de distribution et son point d'entrée CLI n'existent pas encore.

---

## 2. Sprint 1 : `pyproject.toml` et `pip install -e .`

Vos sections `dependencies` et `[project.scripts]` :

```toml
dependencies = [
    "numpy>=2.0",
    "pandas>=2.2",
    "scikit-learn>=1.5",
    "joblib>=1.4",
    "httpx>=0.27",
]

[project.scripts]
maintai-predict = "maintai.cli:main"
```

Pourquoi `pytest` et `fastapi` ne sont-ils pas dans `dependencies` ?

Parce que `dependencies` ne doit contenir que les bibliothèques indispensables au cœur du package `maintai/` (données, modèle, prédiction et client HTTP). `fastapi` et `uvicorn` ne servent que si l'utilisateur déploie le serveur API (`[project.optional-dependencies] api`), `streamlit` uniquement pour l'interface (`ui`), et `pytest` / `ruff` uniquement pour les développeurs (`dev`). On évite ainsi d'alourdir inutilement l'installation d'un collègue qui n'utilise que la CLI `maintai-predict`.

Sortie de `pip show maintai` (les quatre premières lignes) :

```text
Name: maintai
Version: 0.2.0
Summary: Prédiction de panne à partir de relevés de capteurs
Home-page:
```

*(Avec `Editable project location: C:\Users\HP\smart_app\TP\TP4\TP4_Faris_Mohamed`.)*

Dernière ligne de `python -m pytest` à la fin du sprint 1 :

```text
======================= 27 passed, 1 warning in 31.66s ========================
```

Placez-vous dans un autre dossier (`cd %TEMP%`) et lancez `maintai-predict 72 6 85 15000`, puis `python -c "import maintai; print(maintai.__file__)"`. Qu'affichent ces deux commandes ? Où Python trouve-t-il le code de `maintai` ?

- `maintai-predict 72 6 85 15000` affiche : `Probabilité de panne : 95 % (ALERTE)`
- `python -c "import maintai; print(maintai.__file__)"` affiche : `C:\Users\HP\smart_app\TP\TP4\TP4_Faris_Mohamed\maintai\__init__.py`

Python trouve le code directement dans le dossier source du projet (et non dans un sous-dossier copié de `site-packages`) grâce au hook d'installation éditable déposé dans `.venv\Lib\site-packages`.

Modifiez le message affiché par `maintai/cli.py`, puis relancez `maintai-predict` sans réinstaller. Le changement est-il visible ? Pourquoi ?

**Oui**, le changement est immédiatement visible sans réinstaller (`[EDITABLE] Probabilité de panne : 95 % (ALERTE)`). L'installation `pip install -e .` crée un lien dynamique vers le répertoire source local : toute modification de code dans `maintai/` est exécutée directement au lancement suivant.

---

## 3. Sprint 2 : construire et installer le wheel

Sortie de `dir dist` après `python -m build` :

```text
02/12/2026  22:08            11 609 maintai-0.2.0-py3-none-any.whl
02/12/2026  22:07            12 232 maintai-0.2.0.tar.gz
```

Contenu du wheel (`tar -tf dist\maintai-0.2.0-py3-none-any.whl`). Le modèle, les tests et `ui/` y sont-ils ? Pourquoi ?

```text
maintai/__init__.py
maintai/cli.py
maintai/client.py
maintai/config.py
maintai/data.py
maintai/dataset.py
maintai/predict.py
maintai/train.py
maintai/api/__init__.py
maintai/api/main.py
maintai/api/schemas.py
maintai/api/security.py
maintai-0.2.0.dist-info/METADATA
maintai-0.2.0.dist-info/WHEEL
maintai-0.2.0.dist-info/entry_points.txt
maintai-0.2.0.dist-info/top_level.txt
maintai-0.2.0.dist-info/RECORD
```

**Non**, ni `models/`, ni `tests/`, ni `ui/` ne figurent dans le wheel. Dans `pyproject.toml`, `[tool.setuptools.packages.find]` restreint explicitement l'empaquetage à `include = ["maintai*"]` : le wheel distribue uniquement le code importable du package Python, jamais les artefacts binaires entraînés ni les scripts de test ou d'interface.

Dans un environnement neuf (`%TEMP%\essai`), installez le wheel et lancez `maintai-predict` :

| Étape | Ce qui s'affiche |
|---|---|
| sans `MAINTAI_MODELS_DIR` | `Modèle introuvable : C:\Users\HP\AppData\Local\Temp\essai\.venv\Lib\site-packages\models\model.joblib` — `Entraînez-le (python -m maintai.train) ou indiquez son dossier dans MAINTAI_MODELS_DIR.` |
| avec `MAINTAI_MODELS_DIR` vers vos `models` | 3 avertissements `InconsistentVersionWarning: Trying to unpickle estimator StandardScaler / LogisticRegression / Pipeline from version 1.8.0 when using version 1.9.1.` puis `Probabilité de panne : 95 % (ALERTE)` |
| après `pip install scikit-learn==1.8.0` | `Probabilité de panne : 95 % (ALERTE)` (sans aucun avertissement) |

D'où vient l'avertissement `InconsistentVersionWarning` ? Quelle ligne de `models/model_info.json` permet de le comprendre ?

`pyproject.toml` spécifie `"scikit-learn>=1.5"` : dans le nouvel environnement, `pip` a donc installé la version la plus récente disponible (`1.9.1`), alors que le fichier `model.joblib` a été sérialisé avec `1.8.0`. La ligne suivante de `models/model_info.json` l'explique explicitement :

```json
  "sklearn_version": "1.8.0"
```

---

## 4. Questions de compréhension

1. **Quelle différence entre `requirements.txt` et la liste `dependencies` de `pyproject.toml` ?**
   - `pyproject.toml` (`dependencies`) utilise des bornes minimales (`>=`, ex. `"scikit-learn>=1.5"`) pour que le package reste compatible et installable aux côtés d'autres bibliothèques chez un utilisateur.
   - `requirements.txt` fige les versions exactes (`==`, ex. `scikit-learn==1.8.0`) afin de garantir la reproductibilité complète de l'environnement d'entraînement et de production (indispensable pour relire un modèle sérialisé avec `joblib`).
2. **Quelle différence entre `pip install -e .` et `pip install dist\maintai-0.2.0-py3-none-any.whl` ?**
   - `pip install -e .` réalise une installation **éditable** (un lien vers le dossier de travail) utilisée pour le développement : chaque modification du code source est prise en compte sans réinstallation.
   - `pip install dist\maintai-0.2.0-py3-none-any.whl` installe une **copie autonome et figée** du code dans `site-packages`, utilisée pour livrer et déployer l'application sur une autre machine sans avoir besoin du dépôt source.
3. **Qu'est-ce qu'un « point d'entrée » (`[project.scripts]`) ? Où pip crée-t-il le fichier `maintai-predict.exe` ?**
   - Un point d'entrée déclare une commande système (`maintai-predict`) et l'associe à une fonction Python (`maintai.cli:main`).
   - Sur Windows, lors de l'installation du package, `pip` génère automatiquement l'exécutable `maintai-predict.exe` dans le dossier `.venv\Scripts\` de l'environnement virtuel actif.

---

## 5. Le rendu Git

- Branche et dépôt : branche `tp4` fusionnée dans `main` sur `https://github.com/medf55/smart_app_G1`
- Le tag `tp4` existe sur GitHub : **oui**
- `git status` avant le commit : `dist/`, `build/` ou `maintai.egg-info/` apparaissaient-ils ? **non** (strictement exclus par `.gitignore`)

---

## 6. Ce qui reste flou

L'automatisation complète de la livraison des trois artefacts (wheel Python + modèle `models/` + versions exactes) vers un environnement cible sans intervention manuelle — ce que la suite du cours aborde avec le suivi d'expériences (MLflow), le versionnement des données/modèles (DVC) et la conteneurisation Docker.
