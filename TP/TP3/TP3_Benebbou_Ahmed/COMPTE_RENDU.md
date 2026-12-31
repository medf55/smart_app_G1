# Compte rendu · TP3 : une interface Streamlit pour MaintAI

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 16/12/2026

---

## 1. Mise en place

Dernière ligne de `python -m pytest` juste après la mise en place :

```
5 failed, 18 passed, 1 warning in 28.98s
```

Quels fichiers de tests échouent, et quelle erreur donnent-ils ?

- `tests/test_client.py` (3 tests) : `NotImplementedError`, car `MaintaiClient.predict` n'est pas encore écrite.
- `tests/test_ui.py` (2 tests) : `IndexError: list index out of range`. La page s'ouvre, mais elle ne contient encore aucun `st.metric` ; `at.metric[0]` n'existe donc pas.

## 2. Lancer Streamlit

`streamlit run ui/app.py` affiche :

```
ui\app.py:9 in <module>
  >  9 from maintai.client import APIError, MaintaiClient
ModuleNotFoundError: No module named 'maintai'
```

Pourquoi `python -m streamlit run ui/app.py` fonctionne-t-elle et pas la première ?

`python -m` ajoute le dossier courant (la racine du projet) à `sys.path` : Python y trouve le dossier `maintai/`. Avec `streamlit run`, c'est le dossier du script (`ui/`) qui est ajouté, et il ne contient pas `maintai`.

## 3. Sprint 1 : l'onglet « Données »

```python
c1, c2, c3 = st.columns(3)
c1.metric("Relevés", len(df))
c2.metric("Taux de panne", f"{df.failure.mean():.1%}")
c3.metric("Température moyenne", f"{df.temperature_c.mean():.1f} °C")

variable = st.selectbox("Variable à étudier", FEATURES)
par_tranche = df.groupby(pd.cut(df[variable], bins=10), observed=True).failure.mean()
par_tranche.index = [round(tranche.mid, 1) for tranche in par_tranche.index]  # milieu de la tranche
st.subheader(f"Taux de panne par tranche de {variable}")
st.bar_chart(par_tranche)

st.subheader("Température et vibration")
points = df.assign(panne=df.failure.map({0: "non", 1: "oui"}))
st.scatter_chart(points, x="temperature_c", y="vibration_mm_s", color="panne")
```

| Indicateur | Valeur affichée |
|---|---|
| Relevés | 5000 |
| Taux de panne | 13.6% |
| Température moyenne | 59.8 °C |

Comment évolue le taux de panne quand la vibration augmente ?

Il augmente fortement : 2 % sous 2,2 mm/s, 10 % vers 3,4 mm/s, 32 % vers 5,6 mm/s, 66 % vers 7,8 mm/s, puis 100 % au-delà de 11 mm/s. Les dernières tranches sont à lire avec prudence : elles ne contiennent que 21, 5 et 1 relevés.

Le `print("relance")` :

Le mot `relance` s'affiche à chaque interaction (une fois au chargement, puis une fois par changement de valeur). Streamlit réexécute donc **tout le script**, du haut vers le bas, à chaque action de l'utilisateur. Les curseurs de l'onglet « Prédiction » sont dans un `st.form` : ceux-là ne relancent le script qu'au clic sur « Prédire ».

À quoi sert `@st.cache_data` sur la fonction `charger` ?

Comme tout le script est relancé à chaque clic, le CSV serait relu à chaque fois. Le cache garde le résultat de `charger(path)` en mémoire et le rend directement tant que l'argument ne change pas.

## 4. Sprint 2 : l'onglet « Prédiction »

```python
def predict(self, reading: dict) -> dict:
    """Envoie un relevé ; lève APIError si l'API refuse, httpx.HTTPError si elle est injoignable."""
    headers = {"X-API-Key": self.api_key} if self.api_key else {}
    r = self.http.post("/v1/predict", json=reading, headers=headers)
    if r.status_code != 200:
        raise APIError(r.status_code, r.json().get("detail"))
    return r.json()
```

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
23 passed, 1 warning in 24.43s
```

| Essai | Ce qu'affiche Streamlit |
|---|---|
| valeurs par défaut, bonne clé | Probabilité de panne : 95 %, « ALERTE : le seuil de 0.3 est atteint » |
| valeurs par défaut, fausse clé | « Erreur 401 : Clé API absente ou invalide » |
| API arrêtée | « API injoignable à l'adresse http://localhost:8000 : uvicorn est-il lancé ? » |

Le port 8501 n'est pas dans `MAINTAI_CORS_ORIGINS`, et pourtant la prédiction fonctionne. Pourquoi ?

CORS est une règle appliquée par le **navigateur** aux requêtes JavaScript. Ici, c'est le processus Python de Streamlit qui appelle l'API avec `httpx` : le navigateur ne parle qu'à Streamlit, et aucune vérification CORS n'a lieu.

## 5. Questions de compréhension

1. Dans la page web du TP2, qui envoie la requête à l'API ? Et dans Streamlit ?
   Au TP2, le navigateur (JavaScript, `fetch`). Avec Streamlit, le serveur Streamlit (Python, `httpx`). La clé API ne quitte donc pas le serveur Streamlit vers l'API, mais elle est bien saisie dans le navigateur.
2. Pourquoi les tests de `test_client.py` n'ont-ils pas besoin d'uvicorn ?
   `MaintaiClient` accepte un client HTTP en paramètre (`http=`). Les tests lui passent le `TestClient` de FastAPI, qui appelle l'application directement en mémoire, sans port ni réseau.
3. Page HTML + JavaScript ou Streamlit ?
   Pour une démonstration à un client, Streamlit : les graphiques et les formulaires s'écrivent en quelques lignes de Python. Pour l'application d'un technicien, la page web : elle est plus légère, adaptable au téléphone, et ne relance pas un script entier à chaque clic ; elle supporte mieux beaucoup d'utilisateurs.

## 6. Le rendu Git

- Lien de la pull request : https://github.com/medf55/smart_app_G1/pull/4 (TP3 à TP9)
- Le tag `tp3` existe sur GitHub : oui, posé par le groupe ; il ne contient pas ma version, ajoutée ensuite par la pull request
- `git status` avant le commit : `.env`, `data/` ou `models/` apparaissaient-ils ? non (seul `data/.gitkeep` est suivi)

## 7. Ce qui reste flou

(à compléter)
