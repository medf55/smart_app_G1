# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 16/12/2026

---

## 1. Mise en place

Où se trouve le fichier `ci.yml` dans le dépôt ?

`.github/workflows/ci.yml`, à la racine du dépôt. Au TP7, il travaillait dans `TP/TP7/TP7_Benebbou_Ahmed` (`working-directory`) ; il a ensuite été repris pour les TP8 et TP9.

Dernière ligne de `python -m pytest` après la mise en place :

```
8 failed, 42 passed, 4 warnings in 50.65s
```

## 2. Sprint 1 : le fichier ci.yml

Les deux jobs :

```yaml
jobs:
  test:
    runs-on: ubuntu-latest             # une machine Linux neuve, prêtée par GitHub
    steps:
      - uses: actions/checkout@v5      # 1. récupérer le code du commit
      - uses: actions/setup-python@v6  # 2. installer Python, comme sur nos PC
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP/TP7/TP7_Benebbou_Ahmed/requirements.txt
      - run: pip install -r requirements.txt   # 3. les bibliothèques figées, puis le package
      - run: pip install -e .
      - run: ruff check maintai tests ui       # 4. le lint
      - run: python -m maintai.dataset         # 5. les données, puis le modèle
      - run: python -m maintai.train
      - run: python -m pytest                  # 6. les tests
      - uses: actions/upload-artifact@v6       # 7. le modèle produit, téléchargeable depuis la page du run
        with:
          name: maintai-modele
          path: |
            TP/TP7/TP7_Benebbou_Ahmed/models/
            TP/TP7/TP7_Benebbou_Ahmed/data/sensors.csv

  image:
    needs: test                        # seulement si le job test est vert
    runs-on: ubuntu-latest
    permissions:
      contents: read                   # lire le code
      packages: write                  # publier l'image sur ghcr.io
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

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/medf55/smart_app_G1/actions/runs/49865454388 |
| durée | 2 min 4 s |
| étape en échec | aucune : la pull request a été ouverte une fois le travail terminé |
| étapes et job « skipped » | « Publier l'image » : le run ne vient pas d'un tag `v*` |
| tests en échec (journal de l'étape rouge) | aucun |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/` :

L'onglet Actions ne montre aucun run : GitHub ne lit les workflows que dans `.github/workflows/` à la racine du dépôt. Il n'y a pas de message d'erreur ; seul `tests/test_ci.py` signale le problème.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

`main` doit toujours fonctionner : tout le groupe part de cette branche. Si elle est rouge, chacun récupère le bug, et on ne sait plus si un nouvel échec vient de son propre travail. Un tag posé dessus publierait aussi une version cassée.

## 3. Sprint 2 : surveiller

Dernière ligne de `python -m pytest` à la fin du sprint 2 : `50 passed, 4 warnings in 47.85s`. `ruff check maintai tests ui` : `All checks passed!`.

`docker compose logs api` :

```
api-1  | 2026-12-16 14:48:17,705 INFO GET /health 200 3.3 ms
api-1  | 2026-12-16 14:48:17,767 INFO POST /v1/predict 401 4.0 ms
```

Réponse de `GET /stats` après les essais :

```
{"requests":102,"errors":0,"mean_latency_ms":53.1,"by_status":{"200":101,"401":1}}
```

Le 401 n'est pas compté dans `errors` : c'est une erreur du client, pas une panne du service.

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | température 0,02 ; vibration 0,06 ; charge 0,02 ; heures 0,12 : pas de dérive | 0 |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | `temperature_c` **0,76 DÉRIVE** ; vibration 0,03 ; charge 0,04 ; heures 0,13 | 1 |

Le run de la pull request : https://github.com/medf55/smart_app_G1/actions/runs/49865454388, 2 min 4 s, vert. La pull request regroupe les TP3 à TP9 et `ci.yml` pointe maintenant sur le dossier du TP9, qui reprend le code et les tests du TP7 : c'est ce dossier que le run a testé.

## 4. Sprint 3 : publier et déployer

> Les images ont été publiées depuis mon dépôt de test (`BENEBBOU/test_Tp9`), avec le même `ci.yml`. Elles contiennent le code du TP9, qui reprend tout le TP7. Le déploiement a été testé sur mon PC, dans un dossier sans code source ni Python. Le test depuis un **autre** PC reste à faire.

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
Image publiée : ghcr.io/benebbou/maintai:v0.7.0
Image publiée : ghcr.io/benebbou/maintai:v0.7.1
```

Runs : https://github.com/BENEBBOU/test_Tp9/actions/runs/49868298202 (v0.7.0) et https://github.com/BENEBBOU/test_Tp9/actions/runs/49868319814 (v0.7.1), verts tous les deux, 102 tests passés. Les images sont publiques : elles se téléchargent sans se connecter à ghcr.io.

Sur le PC de déploiement (mon PC pour l'instant), sortie de `docker compose ps` :

```
NAME                        IMAGE                             SERVICE   STATUS          PORTS
deploiement_maintai-api-1   ghcr.io/benebbou/maintai:v0.7.0   api       Up 13 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
deploiement_maintai-ui-1    ghcr.io/benebbou/maintai:v0.7.0   ui        Up 12 seconds   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | (à compléter) |
| l'interface Streamlit | `http://<IP>:8501` | (à compléter) |
| `simulate --url ... --hotter 15` | `http://<IP>:8000` | (à compléter) |

Depuis mon propre PC, par son adresse réseau `192.168.172.231` : `/health` répond `{"status":"ok","model_loaded":true}` et l'interface répond 200. Cela montre que les ports sont publiés sur le réseau, mais pas que le pare-feu laisse entrer un autre PC.

Sortie de `docker compose exec api python -m maintai.drift` après `simulate --hotter 15` :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.48   DÉRIVE
  vibration_mm_s   écart  0.06   ok
  load_pct         écart  0.02   ok
  runtime_hours    écart  0.12   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2 ?

Au sprint 2, le journal contenait déjà 50 relevés normaux : la moyenne portait sur 50 relevés normaux et 50 relevés chauds, ce qui divise l'écart par deux (0,76). Ici, le journal est neuf et ne contient que des relevés chauds : 15 °C de plus, pour un écart-type de 10 °C, donnent environ 1,5. En service, il vaudrait mieux calculer la dérive sur une fenêtre récente que sur tout le journal.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/benebbou/maintai:v0.7.0` | 0.7.0 | 178 s (premier téléchargement de l'image, puis démarrage) |
| version 2 | `ghcr.io/benebbou/maintai:v0.7.1` | 0.7.1 | 309 s de téléchargement + 18 s de redémarrage |
| retour arrière | `ghcr.io/benebbou/maintai:v0.7.0` | 0.7.0 | 14 s : l'image est déjà sur le PC |

Le premier essai de mise à jour a échoué : le téléchargement s'est coupé (`unexpected EOF`). Les conteneurs sont restés en v0.7.0 et le service a continué de répondre. La v0.7.1 ne change qu'un numéro de version, mais elle a téléchargé une couche de 215 Mo : la CI reconstruit l'image sans cache, donc la couche des bibliothèques change à chaque version.

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, `compose.yaml`, un `.env` (nom de l'image et clés), et les dossiers `models/` et `data/`, téléchargés depuis l'artefact `maintai-modele` du run v0.7.0. Il n'y a ni Python, ni code source, ni Git.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Tableau rempli d'après mes connaissances générales de ces outils ; je n'ai pas utilisé Kubeflow ni Azure ML dans ce TP.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | nos PC et les machines de GitHub | un cluster Kubernetes | le cloud Azure |
| Ce qu'il faut installer ou payer | Docker et des outils gratuits | un cluster à installer et à administrer | un abonnement ; le calcul et le stockage sont facturés |
| Suivi des expériences | MLflow, base locale | intégré, à côté des pipelines | intégré, compatible avec MLflow |
| Pipeline d'entraînement planifié | possible avec `schedule` dans Actions, limité | oui, c'est son point fort | oui, pipelines et planification |
| Mise en service du modèle | FastAPI et Docker Compose, à la main | KServe, avec montée en charge automatique | points de terminaison gérés |
| Surveillance | nos journaux, `/stats` et `drift.py` | à assembler (Prometheus, Grafana) | surveillance et dérive intégrées |
| Quand ça vaut la complexité | une petite équipe, un ou deux modèles | beaucoup de modèles et une équipe qui connaît Kubernetes | une entreprise déjà sur Azure, sans équipe d'infrastructure |

Pour MaintAI aujourd'hui, que recommandez-vous ?

Notre chaîne : il y a un seul modèle léger, qui s'entraîne en quelques secondes, et elle ne coûte rien. Je changerais d'avis s'il fallait réentraîner souvent plusieurs modèles, servir plusieurs usines avec une garantie de disponibilité, ou si l'entreprise était déjà sur Azure.

## 6. Décision : l'ADR 006

L'image vient de ghcr.io, publiée par la CI sur un tag `v*` ; le modèle vient de l'artefact de la CI, copié dans `models/`. Pour revenir en arrière, on remet l'ancien tag dans `MAINTAI_IMAGE` et on relance `docker compose up -d`.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie, sur une machine neuve, que le code s'installe, respecte le lint, s'entraîne, passe les tests et se construit en image. Elle ne vérifie pas la qualité du modèle sur des données réelles, ni le déploiement, ni ce qu'aucun test ne couvre.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*` ?
   Un tag est une décision : « cette version est livrable ». Publier à chaque push remplirait le registre de versions intermédiaires, et on ne saurait plus laquelle déployer ni vers laquelle revenir.
3. D'où vient le mot de passe de ghcr.io ?
   De `secrets.GITHUB_TOKEN`, un jeton créé par GitHub pour chaque run et valable seulement pendant ce run. Ses droits viennent du bloc `permissions` (`packages: write`).
4. `/health` répond `ok` mais les prédictions sont fausses. Quel niveau peut le voir ?
   Le troisième, la surveillance du modèle : le journal des prédictions et la détection de dérive. `/health` et les compteurs de requêtes ne voient que des réponses 200. La dérive ne porte toutefois que sur les entrées ; pour mesurer les erreurs, il faudrait connaître les pannes réelles.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/medf55/smart_app_G1/pull/4 (TP3 à TP9)
- La CI est verte sur la pull request : oui
- Le tag `tp7` existe sur GitHub : non, pas encore (les tags `v0.7.0` et `v0.7.1` sont sur `BENEBBOU/test_Tp9`)
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? non

## 9. Ce qui reste flou

(à compléter)
