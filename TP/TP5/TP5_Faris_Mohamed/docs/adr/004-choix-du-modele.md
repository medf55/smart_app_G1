# ADR 004 : Choix du modèle et du seuil de décision pour MaintAI

Date : 02/12/2026 · Auteur : Faris Mohamed (Groupe G1)

## Contexte
MaintAI doit détecter les machines à risque de panne afin de planifier la maintenance préventive chaque matin. Comme établi dans l'étude de conception, le coût des erreurs est fortement asymétrique : manquer une panne (faux négatif) provoque une journée complète d'arrêt de production, alors qu'une fausse alerte (faux positif) ne coûte qu'une heure d'inspection technicien. Les critères d'acceptation exigent un **rappel (recall) >= 0,75** tout en conservant une **précision >= 0,50**.

Plusieurs combinaisons d'algorithmes, de régularisation et de seuils ont été tracées dans MLflow sur le jeu de données v1 (`data_md5` : `73e0b7cb3c6f795c70c3ddf970b99c15`, 5 000 relevés, `n_train = 4000`) :

| Run MLflow (`run_id`) | Modèle (`C`, `threshold`) | Recall | Précision | Accuracy |
|---|---|---:|---:|---:|
| `210e9fa0c98f4bc4905e6f042ec677ac` | `logreg` (`C=1.0`, `threshold=0.3`) | 0,750 | 0,622 | 0,904 |
| `88b816645ed6435c81f29e163e21d6fd` | `logreg` (`C=0.01`, `threshold=0.3`) | 0,691 | 0,653 | 0,908 |
| **`d9c41f0729a740978fee8850d5873727`** | **`logreg` (`C=1.0`, `threshold=0.2`)** | **0,838** | **0,543** | **0,882** |
| `9e2195db410d44efa49273e53a55480e` | `forest` (`threshold=0.3`) | 0,728 | 0,562 | 0,886 |
| `809d2a0eafe244d78e8e65f9715c0b09` | `forest` (`threshold=0.2`) | 0,831 | 0,479 | 0,854 |

## Options étudiées
1. **`logreg` avec `C=1.0` et `threshold=0.3` (run `210e9fa0c98f4bc4905e6f042ec677ac`)** : atteint juste la borne minimale de rappel (`0,750`) avec une meilleure précision (`0,622`), mais laisse passer 25 % des pannes.
2. **`logreg` avec `C=0.01` et `threshold=0.3` (run `88b816645ed6435c81f29e163e21d6fd`)** : précision plus haute (`0,653`), mais rappel insuffisant (`0,691 < 0,75`).
3. **`forest` avec `threshold=0.3` ou `0.2` (runs `9e2195db...` / `809d2a0e...`)** : moins performant que la régression logistique sur ces 4 variables continues (`recall=0,728` à `0,3`, et `precision=0,479 < 0,50` à `0,2`), tout en étant plus lourd à sérialiser.
4. **`logreg` avec `C=1.0` et `threshold=0.2` (run `d9c41f0729a740978fee8850d5873727`)** : meilleur rappel (`0,838`, soit près de 84 % des pannes détectées) tout en maintenant la précision au-dessus du seuil d'acceptation (`0,543 >= 0,50`).

## Décision
Nous retenons la **régression logistique (`logreg`, `C=1.0`) avec un seuil d'alerte `threshold=0.2`**, correspondant au run MLflow :
- **`run_id` :** `d9c41f0729a740978fee8850d5873727`
- **`data_md5` :** `73e0b7cb3c6f795c70c3ddf970b99c15`

Ce choix répond directement à la contrainte métier principale : maximiser la détection des pannes réelles (`recall = 0,838`) sans franchir sous la barre de 50 % de précision.

## Conséquences
- **Ce qu'on accepte en échange :** La précision passe de `0,622` (au seuil `0,3`) à `0,543` (au seuil `0,2`), ce qui génère davantage de fausses alertes (environ 46 % des alertes sont des vérifications préventives sans panne imminente), coût jugé acceptable face à un arrêt ligne d'une journée.
- **Reproductibilité :** Le modèle exact, sa signature et son `requirements.txt` (`scikit-learn==1.8.0`) sont archivés dans le run `d9c41f0729a740978fee8850d5873727`, et le jeu de données correspondant (`73e0b7cb3c6f795c70c3ddf970b99c15`) est versionné via DVC (commit `a72b1a4`).
- **À surveiller :** Suivre l'évolution de la charge de l'équipe de maintenance sur les faux positifs et ré-évaluer le seuil sur des données réelles de production (à l'instar du run v2 `95fb38675b4f48d782cde00dcce59605` sur `93fdeef2cac1893c4f720c16457eea75`).
