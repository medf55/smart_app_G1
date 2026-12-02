# Ticket de sortie · Séance 7

**Nom :** Faris Mohamed · **Groupe :** G1  
**Date :** 02/12/2026

---

### 1. Qu’est-ce que le MLOps ajoute au DevOps ?
Le DevOps gère essentiellement les évolutions du **code** (tests automatisés, packaging, intégration/déploiement continus). Le MLOps ajoute la gestion et la traçabilité de deux autres éléments qui évoluent indépendamment du code : les **données** et le **modèle** (avec comparaison des métriques run par run et ré-entraînement en cas de dérive des données).

---

### 2. Que versionnent Git, DVC et MLflow ?
- **Git :** le code source, les tests, la configuration et les fichiers reçus `.dvc`.
- **DVC :** les fichiers de données volumineux (via leur empreinte `md5` et un stockage externe).
- **MLflow :** chaque entraînement (*run*) avec ses hyperparamètres, le `data_md5` des données, ses métriques, le modèle sérialisé et les versions exactes des bibliothèques (`requirements.txt`).

---

### 3. Pourquoi `data/sensors.csv` n’est-il pas dans Git ?
Parce qu'un fichier de données peut être très volumineux et changer fréquemment ; Git en conserverait une copie complète à chaque commit dans l'historique, rendant le dépôt lourd et lent. À la place, Git ne stocke que le petit reçu texte `data/sensors.csv.dvc` (5 lignes avec le `md5` et la taille).

---

### 4. À partir d’un run MLflow, comment retrouver ses données ?
On lit le paramètre **`data_md5`** enregistré dans le run MLflow, puis on retrouve dans l'historique Git le fichier **`data/sensors.csv.dvc`** qui porte ce même `md5` (`git log -p -- data/sensors.csv.dvc` + `git checkout <commit> -- data/sensors.csv.dvc`), et enfin on restaure le fichier exact avec `dvc checkout` (ou `dvc pull`).

---

### 5. Qu’est-ce qui reste flou pour vous ?
Comment brancher un pipeline CI/CD ou un conteneur Docker directement sur un registre MLflow distant et un bucket DVC partagé pour automatiser le déploiement d'un nouveau modèle validé.
