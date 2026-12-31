# ADR 004 : choix du modèle et du seuil d'alerte

Date : 16/12/2026 · Auteur : BENEBBOU Ahmed

## Contexte
MaintAI alerte l'équipe de maintenance avant une panne. Une panne manquée (arrêt de production) coûte plus cher qu'une fausse alerte (une vérification inutile) : le rappel compte plus que l'accuracy.

## Options étudiées
Runs MLflow sur les données v1 (`data_md5` `73e0b7cb…`, 1000 relevés de test, 136 pannes) :

| Option | recall | precision | accuracy |
|---|---|---|---|
| Régression logistique, C = 1, seuil 0,3 | 0,750 | 0,622 | 0,904 |
| Régression logistique, C = 0,01, seuil 0,3 | 0,691 | 0,653 | 0,908 |
| Régression logistique, C = 1, seuil 0,2 | 0,838 | 0,543 | 0,882 |
| Régression logistique, C = 1, seuil 0,1 | 0,919 | 0,434 | 0,826 |
| Forêt aléatoire, seuil 0,3 | 0,728 | 0,562 | 0,886 |

1. Seuil 0,3 : peu de fausses alertes, mais une panne sur quatre est manquée.
2. Seuil 0,2 : 12 pannes détectées de plus, pour environ 34 fausses alertes de plus.
3. Seuil 0,1 : encore 11 pannes de plus, mais environ 67 fausses alertes de plus ; les techniciens risquent de ne plus y croire.
4. Forêt aléatoire : moins bonne que la régression logistique au même seuil, et plus lourde.

## Décision
Régression logistique, C = 1, seuil 0,2, entraînée sur les données v2.

- Run MLflow : `5ba9eb6a9119499c832665ff4fc91aad`
- Données : `data_md5` `93fdeef2cac1893c4f720c16457eea75` (8000 relevés)
- Mesures de ce run : recall 0,824, precision 0,567, accuracy 0,897

## Conséquences
- Un peu plus de quatre alertes sur dix sont fausses : il faut le dire aux techniciens.
- Le seuil doit être passé à l'entraînement (`--threshold 0.2`) ou fixé par `MAINTAI_THRESHOLD` ; la valeur par défaut du code reste 0,3.
- Le rapport entre le coût d'une panne et celui d'une fausse alerte est une hypothèse (supérieur à 3) : à vérifier avec l'atelier.
- Les données sont synthétiques : refaire ces mesures sur des données réelles avant toute mise en service.
