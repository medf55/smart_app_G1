# Compte rendu · TP5 : suivre les entraînements (MLflow) et versionner les données (DVC)

**Groupe :** G1  ·  **Membres :** Faris Mohamed  ·  **Date :** 02/12/2026

> Ce fichier consigne les résultats, mesures et analyses de la Séance 7 (TP5) dans `TP/TP5/TP5_Faris_Mohamed`.
> Toutes les sorties de commandes, métriques MLflow et empreintes DVC proviennent d'exécutions réelles.

---

## 1. Mise en place (dans `TP/TP5/TP5_Faris_Mohamed`)

Dernière ligne de `python -m pytest` après `pip install -r requirements.txt` et `pip install -e .` :

```text
================== 5 failed, 27 passed, 2 warnings in 28.51s ==================
```

Quels tests échouent, et pourquoi ?

Les 5 tests qui échouent sont tous dans `tests/test_tracking.py` (`test_training_creates_a_run`, `test_run_records_metrics`, `test_run_records_data_version`, `test_run_stores_the_model`, `test_options_change_the_run`). Ils échouent avec `AssertionError: aucun run MLflow : log_run n'a rien enregistré` car la fonction `log_run` dans `maintai/tracking.py` retourne encore `""` sans rien logger dans MLflow.

Avant `pip install -e .`, où pointait le package `maintai` installé dans l'environnement ? Et après ?

- **Avant `pip install -e .` :** `Version: 0.2.0` et `Editable project location: C:\Users\HP\smart_app\TP\TP4\TP4_Faris_Mohamed`
- **Après `pip install -e .` :** `Version: 0.3.0` et `Editable project location: C:\Users\HP\smart_app\TP\TP5\TP5_Faris_Mohamed`

---

## 2. Sprint 1 : MLflow

Votre fonction `log_run` (`maintai/tracking.py`) :

```python
def log_run(params: dict, metrics: dict, model, X_example, data_path: Path) -> str:
    """Enregistre un entraînement : paramètres, version des données, métriques et modèle. Renvoie l'id du run."""
    mlflow.set_experiment(EXPERIMENT)
    with mlflow.start_run() as run:
        mlflow.log_params(params)
        mlflow.log_param("data_md5", file_md5(data_path))
        mlflow.log_metrics(metrics)
        mlflow.sklearn.log_model(
            model,
            name="model",
            input_example=X_example,
            skops_trusted_types=TRUSTED_TYPES,
        )
        return run.info.run_id
```

Dernière ligne de `python -m pytest` à la fin du sprint 1 :

```text
======================= 32 passed, 4 warnings in 44.57s =======================
```

Vos runs (au moins quatre), relevés dans `mlflow ui` (mode « Model training ») :

| Commande | recall | precision | accuracy |
|---|---|---|---|
| `python -m maintai.train` | 0.750 | 0.622 | 0.904 |
| `python -m maintai.train --C 0.01` | 0.691 | 0.653 | 0.908 |
| `python -m maintai.train --threshold 0.2` | 0.838 | 0.543 | 0.882 |
| `python -m maintai.train --model forest` | 0.728 | 0.562 | 0.886 |
| `python -m maintai.train --model forest --threshold 0.2` | 0.831 | 0.479 | 0.854 |

Quel run choisiriez-vous pour MaintAI, et pourquoi ? (Rappel : une panne manquée coûte plus cher qu'une fausse alerte.)

Le run **`python -m maintai.train --threshold 0.2`** (`run_id` : `d9c41f0729a740978fee8850d5873727`). Il obtient le meilleur rappel (**0,838**), détectant près de 84 % des pannes, tout en gardant la précision au-dessus de 50 % (**0,543**). La forêt aléatoire (`forest`) ne fait pas mieux (`0,728` au seuil `0,3`, et une précision qui tombe à `0,479` au seuil `0,2`).

Dans `mlflow ui`, ouvrez le modèle d'un run. Quelle version de scikit-learn est indiquée dans son `requirements.txt` ? Quel problème du TP4 cela règle-t-il ?

Le `requirements.txt` enregistré avec le modèle indique **`scikit-learn==1.8.0`** (ainsi que `numpy==2.4.4`, `pandas==3.0.2`, `scipy==1.18.1`, `mlflow==3.18.0`, `skops==0.16.0`).  
Cela règle le problème d'**`InconsistentVersionWarning`** rencontré au TP4 : lorsqu'on livrait uniquement le wheel avec `scikit-learn>=1.5`, un environnement neuf installait `scikit-learn 1.9.1` pour relire un modèle sérialisé en `1.8.0`. Avec MLflow, chaque modèle embarque automatiquement ses versions exactes.

Où MLflow enregistre-t-il les runs sur votre disque ? Ces fichiers vont-ils dans Git ? Pourquoi ?

MLflow enregistre les paramètres, métriques et métadonnées dans **`mlflow.db`** (base SQLite dans le dossier du TP) et les modèles sérialisés dans **`mlruns/`** (fichiers binaires et artefacts). Ces fichiers ne vont **pas dans Git** (exclus par `.gitignore`) car ils sont volumineux, binaires et locaux à chaque machine d'expérimentation.

---

## 3. Sprint 2 : DVC

Contenu de `data/sensors.csv.dvc` après `dvc add data/sensors.csv` :

```yaml
outs:
- md5: 73e0b7cb3c6f795c70c3ddf970b99c15
  size: 126815
  hash: md5
  path: sensors.csv
```

Comparez la valeur `md5` de ce fichier au paramètre `data_md5` de votre dernier run MLflow. Que constatez-vous ?

La valeur `md5` dans `data/sensors.csv.dvc` (`73e0b7cb3c6f795c70c3ddf970b99c15`) est **strictement identique** au paramètre `data_md5` enregistré dans les runs MLflow sur la v1. On peut ainsi remonter directement d'un run MLflow au fichier `.dvc` (et donc au commit Git) des données exactes qui ont servi à l'entraîner.

Pourquoi `data/sensors.csv` ne va pas dans Git, alors que `data/sensors.csv.dvc` y va ?

`data/sensors.csv` est un fichier de données potentiellement très volumineux qui évolue souvent : Git le conserverait en entier dans son historique à chaque version, ce qui alourdirait durablement le dépôt. `data/sensors.csv.dvc` est un simple « reçu » texte de 5 lignes contenant uniquement le `md5` et la taille : Git versionne ce reçu léger tandis que DVC gère le fichier de données réel dans son cache et son stockage distant.

Après `python -m maintai.dataset --n 8000 --seed 7`, que dit `dvc status` ?

```text
data\sensors.csv.dvc:
	changed outs:
		modified:           data\sensors.csv
```

| Version | Commit Git (`git log --oneline`) | md5 (8 premiers caractères) | Nombre de lignes |
|---|---|---|---:|
| v1 | `a72b1a4` (`TP5 (Faris) : Données v1`) | `73e0b7cb` | 5000 |
| v2 | `31e32e6` (`TP5 (Faris) : Données v2`) | `93fdeef2` | 8000 |

Revenez à la v1 (`git checkout <commit> -- data/sensors.csv.dvc`, puis `dvc checkout`). Combien de lignes contient `data/sensors.csv` ? Puis revenez à la v2.

Après `git checkout a72b1a4 -- data/sensors.csv.dvc` et `dvc checkout`, `data/sensors.csv` contient bien **`5000`** lignes. Après retour avec `git checkout HEAD -- data/sensors.csv.dvc` et `dvc checkout`, il contient de nouveau **`8000`** lignes.

Supprimez `data/sensors.csv` et le dossier `.dvc/cache`, puis lancez `dvc pull`. Que se passe-t-il ?

DVC affiche `A data\sensors.csv` et `1 file fetched and 1 file added` : il télécharge automatiquement le fichier depuis le stockage configuré (`%USERPROFILE%\dvc-stockage`), reconstruit le cache local `.dvc/cache` et restaure `data/sensors.csv` avec ses **`8000`** lignes exactes correspondant au reçu `.dvc` courant.

---

## 4. Relier modèle et données

Entraînez un modèle sur la v2. Dans `mlflow ui`, comparez ce run à celui de la v1 avec les mêmes réglages :

| Run | data_md5 (8 caractères) | n_train | recall | precision |
|---|---|---:|---:|---:|
| v1 (`210e9fa0`) | `73e0b7cb` | 4000 | 0.750 | 0.622 |
| v2 (`95fb3867`) | `93fdeef2` | 6400 | 0.741 | 0.650 |

Peut-on dire que le modèle v2 est « meilleur » ? Pourquoi faut-il être prudent en comparant deux runs entraînés sur des données différentes ?

**Non**, on ne peut pas conclure directement que le modèle v2 est meilleur (d'ailleurs son rappel est légèrement inférieur : `0,741` contre `0,750`, tandis que sa précision monte à `0,650` et son accuracy à `0,916`). Chaque run a été évalué sur son **propre jeu de test** issu de jeux de données différents (`n_test = 1000` avec 13,6 % de pannes en v1 vs `n_test = 1600` avec 12,8 % de pannes en v2). Pour comparer rigoureusement deux modèles, il faut impérativement les évaluer sur le **même jeu de test**.

---

## 5. Décision : l'ADR 004

Rédigé dans [docs/adr/004-choix-du-modele.md](docs/adr/004-choix-du-modele.md) :
- **Modèle et seuil retenus :** Régression logistique (`logreg`, `C=1.0`, `threshold=0.2`)
- **Identifiant du run MLflow :** `d9c41f0729a740978fee8850d5873727` (`recall = 0,838`, `precision = 0,543`, `accuracy = 0,882`)
- **`data_md5` :** `73e0b7cb3c6f795c70c3ddf970b99c15`

---

## 6. Questions de compréhension

1. **Quelle différence entre Git, DVC et MLflow ? Que versionne chacun ?**
   - **Git** versionne le **code source**, la configuration et les petits fichiers reçus `.dvc`.
   - **DVC** versionne les **jeux de données** volumineux (empreinte dans `.dvc` sous Git, contenu dans un cache et un stockage externe).
   - **MLflow** versionne les **entraînements (runs)** : hyperparamètres, `data_md5`, métriques, modèles sérialisés et versions exactes des bibliothèques.
2. **Pourquoi le stockage DVC est-il ajouté avec `--local` dans ce TP ? Que faudrait-il pour que tout le groupe partage les mêmes données ?**
   - L'option `--local` écrit le chemin `C:\Users\<user>\dvc-stockage` dans `.dvc/config.local`, qui est ignoré par Git (`.dvc/.gitignore`) car un dossier personnel Windows n'existe pas chez les coéquipiers.
   - Pour partager les données dans le groupe, il faut configurer un **stockage distant commun** accessible par tous (bucket S3, Google Drive, Azure Blob, serveur SSH/HTTP, etc.) dans `.dvc/config` (sans `--local`) et le commiter dans Git.
3. **Livrer un modèle, c'est trois choses (TP4). Lesquelles, et où sont-elles maintenant ?**
   - Le **code** : dans **Git** (et le wheel `.whl` du TP4).
   - Les **données** : sous **DVC** (le reçu `.dvc` dans Git, le fichier CSV dans le stockage distant).
   - Le **modèle et les versions exactes** : dans **MLflow** (le run identifié par son `run_id`, qui stocke le modèle et son `requirements.txt` exact).

---

## 7. Le rendu Git

- Branche et tag : branche `tp5-faris` fusionnée dans `main` sur `https://github.com/medf55/smart_app_G1` (dans le sous-dossier `TP/TP5/TP5_Faris_Mohamed/` sans modifier les fichiers déjà poussés à la racine de `TP/TP5/`)
- Le tag `tp5-faris` existe sur GitHub : **oui**
- `git status` avant le commit : `mlflow.db`, `mlruns/`, `data/sensors.csv` ou `.dvc/cache` apparaissaient-ils ? **non** (strictement exclus par `.gitignore` et `.dvc/.gitignore`)

---

## 8. Ce qui reste flou

L'orchestration automatique de l'API FastAPI ou d'un conteneur Docker pour charger directement un modèle depuis le Model Registry MLflow par son `run_id` ou alias plutôt que par un dossier local `models/`.
