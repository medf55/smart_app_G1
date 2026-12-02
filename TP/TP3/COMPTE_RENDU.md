# Compte rendu · TP3 : une interface Streamlit pour MaintAI

**Groupe :** G1  ·  **Membres :** Faris Mohamed  ·  **Date :** 02/12/2026

> Ce fichier consigne les résultats, mesures et analyses de la Séance 6 (TP3).
> Les sorties de commandes, métriques et retours d'interface proviennent d'exécutions réelles dans `TP/TP3`.

---

## 1. Mise en place (dans `TP/TP3`)

Dernière ligne de `python -m pytest` juste après la mise en place :

```text
================== 5 failed, 18 passed, 1 warning in 31.40s ===================
```

Quels fichiers de tests échouent, et quelle erreur donnent-ils ?

1. `tests/test_client.py` (3 tests : `test_client_returns_prediction`, `test_client_wrong_key_raises_401`, `test_client_bad_reading_raises_422`) : lèvent `NotImplementedError: TP3 sprint 2 : MaintaiClient.predict` car la méthode `MaintaiClient.predict` n'est pas encore implémentée dans `maintai/client.py`.
2. `tests/test_ui.py` (2 tests : `test_ui_shows_the_data`, `test_ui_shows_the_prediction`) : lèvent `IndexError: list index out of range` sur `at.metric[0]` et `at.metric[-1]` car les onglets de `ui/app.py` n'affichent encore aucun `st.metric(...)`.

---

## 2. Lancer Streamlit

Lancez d'abord `streamlit run ui/app.py`. Que s'affiche-t-il dans le navigateur ?

```text
Traceback (most recent call last):
  File "C:\Users\HP\smart_app\TP\TP3\ui\app.py", line 9, in <module>
    from maintai.client import APIError, MaintaiClient
ModuleNotFoundError: No module named 'maintai'
```

Lancez ensuite `python -m streamlit run ui/app.py`. Pourquoi cette commande fonctionne-t-elle et pas la première ?

Lorsque l'on exécute `streamlit run ui/app.py` (ou un script dans un sous-dossier), Python place le dossier contenant le script (`TP/TP3/ui`) en tête de `sys.path`, et non la racine `TP/TP3` où se trouve le package `maintai/`. En revanche, `python -m streamlit run ui/app.py` lance Streamlit en tant que module depuis le répertoire courant (`TP/TP3`), ce qui ajoute automatiquement `.` (`TP/TP3`) dans `sys.path` et permet à `from maintai.client import ...` de réussir.

---

## 3. Sprint 1 : l'onglet « Données »

Votre code de l'onglet « Données » (de `c1, c2, c3 = ...` jusqu'au nuage de points) :

```python
    c1, c2, c3 = st.columns(3)
    c1.metric("Relevés", len(df))
    c2.metric("Taux de panne", f"{df.failure.mean():.1%}")
    c3.metric("Température moyenne", f"{df.temperature_c.mean():.1f} °C")

    variable = st.selectbox("Variable", FEATURES)
    tranches = pd.cut(df[variable], bins=10)
    taux = df.groupby(tranches, observed=True).failure.mean()
    taux.index = [round(i.mid, 1) for i in taux.index]
    st.subheader(f"Taux de panne selon {variable}")
    st.bar_chart(taux)

    st.subheader("Température et vibration selon les pannes")
    st.scatter_chart(
        df.assign(panne=df["failure"].map({0: "non", 1: "oui"})),
        x="temperature_c",
        y="vibration_mm_s",
        color="panne",
    )
```

| Indicateur | Valeur affichée |
|---|---|
| Relevés | `5000` |
| Taux de panne | `13.6%` |
| Température moyenne | `59.8 °C` |

Choisissez `vibration_mm_s` dans la liste. Comment évolue le taux de panne quand la vibration augmente ?

Le taux de panne augmente très fortement et de façon monotone avec `vibration_mm_s` : il passe de **2,0 %** pour la tranche centrée sur `1.1 mm/s` à **9,8 %** (`3.4 mm/s`), **32,3 %** (`5.6 mm/s`), **66,4 %** (`7.8 mm/s`), **83,6 %** (`10.0 mm/s`), puis atteint **100,0 %** à partir de `12.2 mm/s`. En comparaison, pour `temperature_c`, le taux de panne évolue de **0,0 %** (`27.0 °C`) à environ **37,4 %** (`83.8 °C`). La vibration est donc la variable la plus discriminante des deux.

Ajoutez un `print("relance")` en haut de `ui/app.py`, puis déplacez un curseur. Que voyez-vous dans le terminal, et qu'est-ce que cela montre sur le fonctionnement de Streamlit ?

À chaque interaction avec un widget (en dehors du formulaire ou lors de la soumission), `"relance"` s'affiche une nouvelle fois dans le terminal. Cela montre le modèle d'exécution réactif de Streamlit : à chaque événement utilisateur, l'ensemble du script `ui/app.py` est ré-exécuté de haut en bas avec les nouvelles valeurs de widgets pour recalculer la page.

À quoi sert `@st.cache_data` sur la fonction `charger` ?

`@st.cache_data` mémorise en cache le `DataFrame` retourné par `pd.read_csv(path)` tant que l'argument `path` ne change pas. Comme Streamlit relance tout le script à chaque clic ou changement de widget, ce décorateur évite de relire le fichier CSV sur le disque à chaque interaction et garantit une interface fluide.

---

## 4. Sprint 2 : l'onglet « Prédiction »

Votre méthode `predict` (`maintai/client.py`) :

```python
    def predict(self, reading: dict) -> dict:
        """Envoie un relevé ; lève APIError si l'API refuse, httpx.HTTPError si elle est injoignable."""
        headers = {"X-API-Key": self.api_key} if self.api_key else {}
        r = self.http.post("/v1/predict", json=reading, headers=headers)
        if r.status_code != 200:
            try:
                detail = r.json().get("detail", r.text)
            except ValueError:
                detail = r.text
            raise APIError(r.status_code, detail)
        return r.json()
```

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```text
======================= 23 passed, 1 warning in 19.08s ========================
```

Avec l'API lancée (`uvicorn maintai.api.main:app --reload --env-file .env`) :

| Essai | Ce qu'affiche Streamlit |
|---|---|
| valeurs par défaut, bonne clé | Métrique `Probabilité de panne` : **`95 %`** et bandeau rouge `ALERTE : risque de panne élevé (seuil : 30%).` |
| valeurs par défaut, fausse clé | Bandeau jaune (`st.warning`) : `Erreur 401 : Clé API absente ou invalide` |
| API arrêtée (Ctrl+C dans le terminal d'uvicorn) | Bandeau rouge (`st.error`) : `API injoignable sur http://localhost:8000. Vérifiez qu'uvicorn est lancé.` |

Le port 8501 n'est pas dans `MAINTAI_CORS_ORIGINS`, et pourtant la prédiction fonctionne. Pourquoi ?

Parce que la requête HTTP `POST /v1/predict` n'est pas envoyée par le navigateur web de l'utilisateur, mais par le **serveur Python Streamlit** via `httpx` (`MaintaiClient`). La politique CORS est appliquée uniquement par les navigateurs web ; une communication serveur-à-serveur en Python ne subit aucune restriction CORS.

---

## 5. Questions de compréhension

1. **Dans la page web du TP2, qui envoie la requête à l'API ? Et dans Streamlit ?**
   - Dans la page web du TP2 (`web/index.html`), c'est le **navigateur de l'utilisateur** qui exécute le `fetch(...)` JavaScript et envoie directement la requête HTTP à l'API (ce qui déclenche le contrôle CORS entre l'origine `:5500` et `:8000`).
   - Dans Streamlit (TP3), le navigateur dialogue uniquement avec le serveur Streamlit (port `8501`), et c'est le **processus Python côté serveur** qui appelle l'API via `httpx`.
2. **Pourquoi les tests de `test_client.py` n'ont-ils pas besoin d'uvicorn ?**
   Parce que `MaintaiClient` accepte un paramètre `http: httpx.Client | None = None` (injection de dépendance). Les tests passent la fixture `client` (`fastapi.testclient.TestClient(app)`), qui hérite de `httpx.Client` et achemine les requêtes directement vers l'application ASGI FastAPI en mémoire, sans ouvrir de socket TCP ni démarrer `uvicorn`.
3. **Page HTML + JavaScript (TP2) ou Streamlit (TP3) : laquelle choisiriez-vous pour une démonstration à un client ? Et pour l'application d'un technicien de maintenance ? Pourquoi ?**
   - Pour l'**application d'un technicien de maintenance** (outil interne métier / data), **Streamlit** est idéal : développement très rapide en pur Python, graphiques exploratoires intégrés (`st.bar_chart`, `st.scatter_chart`), curseurs et formulaires prêts à l'emploi, et aucune gestion de CORS côté poste client.
   - Pour une **démonstration à un client externe** ou une interface grand public intégrée à un produit web, une **page HTML/JavaScript** (ou frontend web dédié) est préférable : contrôle total sur le design, l'ergonomie, l'identité visuelle, la réactivité sans rechargement complet du script, et déploiement statique léger découplé du backend Python.

---

## 6. Le rendu Git

- Branche et dépôt : branche `tp3` fusionnée dans `main` sur `https://github.com/medf55/smart_app_G1`
- Le tag `tp3` existe sur GitHub : **oui**
- `git status` avant le commit : `.env`, `data/` ou `models/` apparaissaient-ils ? **non** (strictement exclus par `.gitignore`)

---

## 7. Ce qui reste flou

La gestion de l'état persistant entre les interactions avec `st.session_state` (par exemple pour conserver l'historique des prédictions ou éviter que l'affichage du résultat ne disparaisse lors d'un changement dans l'onglet « Données »), ainsi que la manière sécurisée de fournir ou renouveler la clé API côté serveur Streamlit sans demander au technicien de la ressaisir manuellement à chaque session.
