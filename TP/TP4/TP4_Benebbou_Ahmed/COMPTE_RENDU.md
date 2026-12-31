# Compte rendu · TP4 : MaintAI devient un package Python

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 16/12/2026

---

## 1. Mise en place

Dernière ligne de `python -m pytest` juste après `pip install -r requirements.txt` :

```
2 failed, 25 passed, 1 warning in 11.97s
```

Quels sont les deux tests qui échouent, et pourquoi ?

Les deux tests de `tests/test_package.py` :

- `test_installed_version_matches_the_code` : `importlib.metadata` ne connaît pas `maintai`, car le package n'est pas installé.
- `test_command_is_declared` : la commande `maintai-predict` n'est déclarée nulle part.

Les autres tests passent car, lancés depuis la racine, ils trouvent le dossier `maintai/` sans installation.

## 2. Sprint 1 : `pyproject.toml` et `pip install -e .`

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

`dependencies` s'installe chez tous les utilisateurs du package. `pytest` ne sert qu'aux développeurs (groupe `dev`), et `fastapi` qu'à ceux qui lancent l'API (groupe `api`). Pour `maintai-predict`, aucun des deux n'est utile. On les ajoute à la demande : `pip install "maintai[api]"`.

Sortie de `pip show maintai` :

```
Name: maintai
Version: 0.2.0
Summary: Prédit la probabilité de panne d'une machine à partir de ses relevés de capteurs
Home-page: 
```

Dernière ligne de `python -m pytest` à la fin du sprint 1 :

```
27 passed, 1 warning in 19.43s
```

Depuis un autre dossier (`%TEMP%`) :

```
Probabilité de panne : 95 % (ALERTE)
...\TP4\maintai-starter-tp4\maintai\__init__.py
```

La commande fonctionne depuis n'importe où, et le code vient toujours du dossier du projet : `pip install -e .` n'a pas copié le code, il a enregistré dans `site-packages` un lien vers ce dossier.

Modification du message de `maintai/cli.py` sans réinstaller : le changement est visible tout de suite (`Risque de panne : 95 % (ALERTE)`), puisque l'installation éditable lit directement les fichiers du projet. J'ai ensuite remis le message d'origine.

## 3. Sprint 2 : construire et installer le wheel

Contenu de `dist` après `python -m build` :

```
11647  maintai-0.2.0-py3-none-any.whl
12201  maintai-0.2.0.tar.gz
```

Contenu du wheel :

```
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

Le modèle, les tests et `ui/` n'y sont pas : `[tool.setuptools.packages.find]` ne garde que `maintai*`. Le modèle n'est pas du code, il change à chaque entraînement et se livre à part.

Dans un environnement neuf :

| Étape | Ce qui s'affiche |
|---|---|
| sans `MAINTAI_MODELS_DIR` | `Modèle introuvable : ...\essai\Lib\site-packages\models\model.joblib`, puis le conseil d'entraîner le modèle ou d'indiquer son dossier |
| avec `MAINTAI_MODELS_DIR` vers mes `models` | trois `InconsistentVersionWarning` (StandardScaler, LogisticRegression, Pipeline), puis `Probabilité de panne : 95 % (ALERTE)` |
| après `pip install scikit-learn==1.8.0` | `Probabilité de panne : 95 % (ALERTE)`, sans avertissement |

D'où vient l'avertissement ?

`dependencies` demande `scikit-learn>=1.5` : pip a installé la dernière version, 1.9.1, alors que le modèle a été sauvegardé avec la 1.8.0. La ligne `"sklearn_version": "1.8.0"` de `models/model_info.json` permet de le comprendre. Ici le résultat est le même, mais rien ne le garantit.

## 4. Questions de compréhension

1. `requirements.txt` ou `dependencies` ?
   `requirements.txt` fige les versions exactes (`==`) pour recréer le même environnement de travail, outils compris. `dependencies` donne les besoins minimaux du package (`>=`), pour qu'il s'installe à côté d'autres bibliothèques.
2. `pip install -e .` ou `pip install dist\maintai-0.2.0-py3-none-any.whl` ?
   La première lie l'environnement au dossier source : on modifie, c'est actif. La seconde copie une version figée dans `site-packages` ; le dossier source n'est plus nécessaire. La première sert à développer, la seconde à livrer.
3. Qu'est-ce qu'un point d'entrée ?
   Une commande associée à une fonction Python (`maintai.cli:main`). À l'installation, pip crée `maintai-predict.exe` dans le dossier `Scripts` de l'environnement (`bin` sous Linux).

## 5. Le rendu Git

- Lien de la pull request : https://github.com/medf55/smart_app_G1/pull/4 (TP3 à TP9)
- Le tag `tp4` existe sur GitHub : oui, posé par le groupe ; il ne contient pas ma version, ajoutée ensuite par la pull request
- `git status` avant le commit : `dist/`, `build/` ou `maintai.egg-info/` apparaissaient-ils ? non, ils sont dans `.gitignore`

## 6. Ce qui reste flou

(à compléter)
