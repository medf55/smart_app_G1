# Compte rendu · TP5 : suivre les entraînements (MLflow) et versionner les données (DVC)

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 16/12/2026

---

## 1. Mise en place

Dernière ligne de `python -m pytest` après l'installation :

```
5 failed, 27 passed, 2 warnings in 49.19s
```

Quels tests échouent, et pourquoi ?

Les 5 tests de `tests/test_tracking.py` : « aucun run MLflow : log_run n'a rien enregistré ». `log_run` renvoie une chaîne vide sans rien écrire.

Avant `pip install -e .`, où pointait le package `maintai` ? Et après ?

Avant, vers le dossier du TP4 : l'installation éditable du TP précédent restait active dans l'environnement. Après, vers le dossier du TP5 (version 0.3.0).

## 2. Sprint 1 : MLflow

```python
def log_run(params: dict, metrics: dict, model, X_example, data_path: Path) -> str:
    mlflow.set_experiment(EXPERIMENT)
    with mlflow.start_run() as run:
        # data_md5 relie le run à la version exacte des données (la même empreinte que DVC)
        mlflow.log_params({**params, "data_md5": file_md5(data_path)})
        mlflow.log_metrics(metrics)
        mlflow.sklearn.log_model(model, name="model", input_example=X_example,
                                 skops_trusted_types=TRUSTED_TYPES)
        return run.info.run_id
```

Dernière ligne de `python -m pytest` à la fin du sprint 1 :

```
32 passed, 4 warnings in 83.33s (0:01:23)
```

Les runs, sur les données v1 :

| Commande | recall | precision | accuracy |
|---|---|---|---|
| `python -m maintai.train` | 0.750 | 0.622 | 0.904 |
| `python -m maintai.train --C 0.01` | 0.691 | 0.653 | 0.908 |
| `python -m maintai.train --threshold 0.2` | 0.838 | 0.543 | 0.882 |
| `python -m maintai.train --model forest` | 0.728 | 0.562 | 0.886 |
| `python -m maintai.train --threshold 0.1` | 0.919 | 0.434 | 0.826 |
| `python -m maintai.train --C 0.01 --threshold 0.1` | 0.971 | 0.372 | 0.773 |

Quel run choisir ?

La régression logistique (C = 1) avec un seuil de 0,2. Sur les 1000 relevés de test, il y a 136 pannes :

- de 0,3 à 0,2, on détecte 12 pannes de plus (102 → 114) pour environ 34 fausses alertes de plus (62 → 96), soit 3 par panne gagnée ;
- de 0,2 à 0,1, on détecte 11 pannes de plus, pour environ 67 fausses alertes de plus, soit 6 par panne gagnée.

La forêt est moins bonne que la régression logistique au même seuil, sur le rappel comme sur la précision. Le run qui a la meilleure accuracy (`--C 0.01`, 0,908) a le plus mauvais rappel : l'accuracy n'est pas le bon critère ici.

Quelle version de scikit-learn est indiquée dans le `requirements.txt` du modèle ?

`scikit-learn==1.8.0`. MLflow enregistre avec le modèle les versions exactes qui l'ont produit. Cela règle l'`InconsistentVersionWarning` du TP4 : on sait quelle version réinstaller.

Où MLflow enregistre-t-il les runs ?

Dans `mlflow.db` (paramètres et métriques, en SQLite) et `mlruns/` (les modèles). Ils ne vont pas dans Git : ce sont des fichiers binaires, locaux, qui changent à chaque entraînement et que l'on peut régénérer. Ils sont dans `.gitignore`.

## 3. Sprint 2 : DVC

Contenu de `data/sensors.csv.dvc` (v1) :

```
outs:
- md5: 73e0b7cb3c6f795c70c3ddf970b99c15
  size: 126815
  hash: md5
  path: sensors.csv
```

Comparaison avec `data_md5` du run MLflow :

C'est la même valeur, `73e0b7cb3c6f795c70c3ddf970b99c15`. On peut donc retrouver, à partir d'un run, les données exactes qui ont servi.

Pourquoi `data/sensors.csv` ne va pas dans Git, alors que `data/sensors.csv.dvc` y va ?

Git garde toutes les versions de chaque fichier : des données volumineuses alourdiraient le dépôt pour toujours. Le fichier `.dvc` ne fait que quelques lignes ; il contient l'empreinte qui permet à DVC de retrouver la bonne version dans son stockage.

Après `python -m maintai.dataset --n 8000 --seed 7`, `dvc status` :

```
data\sensors.csv.dvc:
	changed outs:
		modified:           data\sensors.csv
```

| Version | Commit Git | md5 (8 premiers caractères) | Nombre de lignes |
|---|---|---|---|
| v1 | `6e72487` | `73e0b7cb` | 5000 |
| v2 | `90ed4b8` | `93fdeef2` | 8000 |

Retour à la v1 :

`data/sensors.csv` contient de nouveau 5000 relevés (5001 lignes avec l'en-tête). Après le retour à la v2 : 8000 relevés (8001 lignes).

Suppression de `data/sensors.csv` et de `.dvc/cache`, puis `dvc pull` :

```
A       data\sensors.csv
1 file fetched and 1 file added
```

DVC lit l'empreinte dans `sensors.csv.dvc`, récupère le fichier dans le stockage et le remet en place : les 8000 relevés sont revenus.

## 4. Relier modèle et données

Régression logistique, C = 1, seuil 0,3 :

| Run | data_md5 (8 caractères) | n_train | recall | precision |
|---|---|---|---|---|
| v1 | `73e0b7cb` | 4000 | 0.750 | 0.622 |
| v2 | `93fdeef2` | 6400 | 0.741 | 0.650 |

Peut-on dire que le modèle v2 est « meilleur » ?

Non. Le rappel baisse un peu et la précision monte un peu, mais surtout les deux modèles n'ont pas été évalués sur les **mêmes** relevés de test : le jeu de test change avec les données, et le taux de panne aussi (13,6 % pour la v1, 12,8 % pour la v2). Pour comparer, il faudrait évaluer les deux modèles sur un même jeu de test, gardé à part.

## 5. Décision : l'ADR 004

Voir `docs/adr/004-choix-du-modele.md` : régression logistique, C = 1, seuil 0,2, entraînée sur la v2 (`data_md5` `93fdeef2…`), run `5ba9eb6a9119499c832665ff4fc91aad` (recall 0,824, precision 0,567).

## 6. Questions de compréhension

1. Quelle différence entre Git, DVC et MLflow ?
   Git versionne le code et les petits fichiers texte, dont les fichiers `.dvc`. DVC versionne les données volumineuses, stockées hors de Git. MLflow garde la trace des entraînements : paramètres, métriques et modèle de chaque run.
2. Pourquoi le stockage DVC est-il ajouté avec `--local` ?
   Le chemin n'existe que sur mon PC. Avec `--local`, il est écrit dans `.dvc/config.local`, qui n'est pas versionné. Pour partager les données, il faudrait un stockage accessible à tous (S3, Google Drive, serveur SSH) déclaré dans `.dvc/config`, versionné. Dans l'état actuel, un autre membre ne peut donc pas faire `dvc pull` sur mes données ; il peut les régénérer avec `python -m maintai.dataset --n 8000 --seed 7`.
3. Livrer un modèle, c'est trois choses. Lesquelles, et où sont-elles ?
   Le code (Git, et le wheel du TP4), le modèle (MLflow), et les versions des bibliothèques (le `requirements.txt` enregistré avec le modèle).

## 7. Le rendu Git

- Lien de la pull request : https://github.com/medf55/smart_app_G1/pull/4 (TP3 à TP9)
- Le tag `tp5` existe sur GitHub : oui, posé par le groupe ; il ne contient pas ma version, ajoutée ensuite par la pull request
- `git status` avant le commit : `mlflow.db`, `mlruns/`, `data/sensors.csv` ou `.dvc/cache` apparaissaient-ils ? non

## 8. Ce qui reste flou

(à compléter)
