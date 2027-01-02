# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** G1 · **Auteur :** Faris Mohamed · **Date :** 02/01/2027

> Dossier personnel : `TP/TP8/TP8_Faris_Mohamed/` (branche `tp8-faris`, tag `tp8-faris`).
> Toutes les mesures ci-dessous proviennent d'exécutions réelles avec Ollama local (CPU, Windows 11).

---

## 1. Mise en place (dans `TP/TP8/TP8_Faris_Mohamed`)

Sortie de `ollama list` (les deux modèles) :

```
NAME                    ID              SIZE      MODIFIED
qwen3-embedding:0.6b    ac6da0dfba84    639 MB    Less than a second ago
qwen2.5:1.5b            65ec06548149    986 MB    5 weeks ago
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
16 failed, 57 passed, 4 warnings in 37.36s
```

Dernière ligne de `python -m pytest` après implémentation (et `ruff check maintai tests ui` -> `All checks passed!`) :

```
73 passed, 4 warnings in 31.92s
```

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction (formulée avant exécution).** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : `0/5` (le petit modèle `qwen2.5:1.5b` encadre souvent son JSON en Markdown et ne respecte pas les noms/valeurs exacts) · Avec : `5/5`.

Votre classe `Incident` et votre fonction `extraire_incident` (`maintai/llm.py`) :

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    urgence: int = Field(ge=1, le=3)
    temperature_c: float | None = Field(default=None, ge=-20, le=150)


def extraire_incident(message: str, llm: LLM) -> Incident:
    """Demande au LLM de remplir le formulaire ; vérifie ; renvoie l'erreur une fois ; abandonne."""
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for _ in range(2):
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as e:
            consigne = f"{consigne}\n\nRéponse invalide : {e}\nCorrige et réponds uniquement en JSON."
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sorties réelles sur les 5 messages de `messages.txt` (`qwen2.5:1.5b`, `temperature=0`) :

| # | Message | Sans schéma (valid ?) | Avec schéma (temps) | Résultat structuré |
|---|---|---|---|---|
| 1 | `la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin` | `False` (10.2 s, Markdown + clé `"symptom"`) | `True` (6.2 s) | `{"machine": "Presse 3", "symptome": "surchauffe", "urgence": 2, "temperature_c": 85.0}` |
| 2 | `Compresseur C2 : bruit métallique au démarrage, rien d'urgent` | `False` (5.6 s, Markdown + clé `"symptom"`) | `True` (5.8 s) | `{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}` |
| 3 | `fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine` | `False` (5.5 s, Markdown + `"symptom"`/`"urgency"`) | `True` (5.7 s) | `{"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}` |
| 4 | `convoyeur 4 à l'arrêt complet, la ligne est bloquée` | `False` (5.3 s, Markdown + clé `"symptom"`) | `True` (5.9 s) | `{"machine": "Convoyeur 4", "symptome": "arret", "urgence": 2, "temperature_c": null}` |
| 5 | `pompe P7 un peu chaude (62 degrés) mais tourne normalement` | `False` (7.5 s, Markdown + `"symptom"`/`"urgency"`) | `True` (6.3 s) | `{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}` |

Total mesuré : **SANS schéma = `0/5` valides** · **AVEC schéma = `5/5` valides**.

Exemple de deux sorties au format `python -m maintai.llm "..."` :

```
$ python -m maintai.llm "la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin"   # 6.2 s
{"machine": "Presse 3", "symptome": "surchauffe", "urgence": 2, "temperature_c": 85.0}

$ python -m maintai.llm "Compresseur C2 : bruit métallique au démarrage, rien d'urgent"   # 5.8 s
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
```

Un incident **valide mais faux** obtenu :
- Message : `pompe P7 un peu chaude (62 degrés) mais tourne normalement`
- Réponse : `{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}`
- Ce qui est faux : la réponse passe Pydantic sans erreur, mais classe l'incident en `urgence: 2` (et `symptome: "autre"`) alors que le message indique que la machine *« tourne normalement »* et est *« un peu chaude »* (`urgence: 1` et éventuellement `symptome: "surchauffe"` seraient plus cohérents). De même, sur le message 4 (*« ligne bloquée »*), `urgence: 2` est sous-évaluée par rapport à `3`.

## 3. Sprint 2 : chercher par le sens

**Prédiction (formulée avant exécution).** Entre 30 mots et 150 mots : des morceaux de **150 mots** devraient avoir un meilleur `hit@1` et `hit@3` car chaque morceau garde plus de contexte (la question et la réponse restent souvent dans le même chunk) et l'index contient moins de candidats parasites. Des morceaux de **30 mots** risquent de couper les phrases/réponses au milieu.

Vos fonctions `decouper` et `chercher` (`maintai/rag/index.py`) :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    pas = taille - chevauchement
    return [" ".join(mots[i:i + taille]) for i in range(0, max(len(mots) - chevauchement, 1), pas)]


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""
    q = normaliser(embed([question]))[0]
    scores = index.vecteurs @ q
    meilleurs = list(np.argsort(scores)[::-1][:k])
    return [{**index.morceaux[i], "score": round(float(scores[i]), 3)} for i in meilleurs]
```

Sorties réelles de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (`qwen3-embedding:0.6b`, 1024 dimensions, 15 questions) :

```
--- taille=30, chevauchement=10 ---
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 48 s
hit@1 = 0.53 (8/15 questions)
hit@3 = 0.80 (12/15 questions)
  ratée à k=3 : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée à k=3 : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée à k=3 : Quelle pression doit-on avoir aux prises d'air de l'atelier ?

--- taille=60, chevauchement=15 ---
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 36 s
hit@1 = 0.53 (8/15 questions)
hit@3 = 0.87 (13/15 questions)
  ratée à k=3 : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée à k=3 : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?

--- taille=150, chevauchement=30 ---
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 28 s
hit@1 = 0.67 (10/15 questions)
hit@3 = 0.87 (13/15 questions)
  ratée à k=3 : Où faut-il jeter les chiffons pleins d'huile ?
  ratée à k=3 : Quand a-t-on changé la courroie du compresseur C1 ?
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| `30, 10` | 118 | 48 s | `0.53` (8/15) | `0.80` (12/15) |
| `60, 15` | 55 | 36 s | `0.53` (8/15) | `0.87` (13/15) |
| `150, 30` | 22 | 28 s | `0.67` (10/15) | `0.87` (13/15) |

Une question ratée à `(150, 30)` :
- Question : `Où faut-il jeter les chiffons pleins d'huile ?` (attendu : `manuel_atelier.md` / `fût rouge`)
- Morceaux rendus :
  1. `0.432 manuel_atelier.md` : `les poubelles ordinaires. Les huiles usagées sont vidées dans la cuve de récupération de 1 000 litres...`
  2. `0.367 procedure_lubrification.md` : `# Procédure : lubrification des roulements...`
  3. `0.343 notice_tour.md` : `# Notice : tour à commande numérique TN-400...`
- **Explication :** le bon document (`manuel_atelier.md`) est bien classé n°1, mais la coupure à 150 mots commence juste après « les poubelles ordinaires » : la mention `fût rouge` se trouve dans le morceau précédent du même fichier, qui n'est pas entré dans le top 3.

## 4. Décision : l'ADR 007 « taille des morceaux »

Voir [docs/adr/007-taille-des-morceaux.md](docs/adr/007-taille-des-morceaux.md) : choix retenu de `(150, 30)` car il maximise `hit@1` (`0.67`), égale le meilleur `hit@3` (`0.87`), réduit l'index à 22 morceaux et diminue le temps d'indexation à `28 s`.

## 5. Questions de compréhension

1. **Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?**
   Pour injecter un faux LLM (`faux_llm`) dans les tests unitaires sans dépendre d'Ollama ni du réseau. Sinon, la CI GitHub échouerait (aucun serveur Ollama ni GPU disponible sur `ubuntu-latest`) et serait lente et non déterministe.
2. **Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?**
   Non : ce test vérifie uniquement que **notre code** renvoie bien le message d'erreur de validation lors d'une seconde tentative avec un faux LLM. Il ne prouve pas que `qwen2.5:1.5b` sait réellement s'auto-corriger sur un cas réel.
3. **Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?**
   Parce que chaque modèle projette le texte dans son propre espace vectoriel (dimensions et géométrie différentes) : calculer un produit scalaire entre deux vecteurs issus de modèles différents n'a aucun sens sémantique.
4. **Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?**
   Pas forcément : cela dépend du modèle d'embedding et du corpus. Ici, avec `qwen3-embedding:0.6b`, `0.432` suffit à placer `manuel_atelier.md` en tête, tandis que des morceaux sans lien tournent autour de `0.34`. Il faut donc calibrer un seuil (comme `SCORE_MIN` au TP9) sur des questions dans et hors corpus.

## 6. Le rendu Git

- Branche : `tp8-faris` (fusionnée sur `main`)
- Tag : `tp8-faris`
- Dossier : `TP/TP8/TP8_Faris_Mohamed/` (sans modifier `TP/TP8/TP8_Benebbou_Ahmed/`)
- `.github/workflows/ci.yml` mis à jour vers `working-directory: TP/TP8/TP8_Faris_Mohamed`
- Audit avant commit : aucun fichier `index/`, `models/`, `data/*.csv` ou `.env` n'est versionné.
- Note : le `git push` est bloqué par une erreur d'authentification GitHub sur ce poste (token invalide).

## 7. Ce qui reste flou

- Comment améliorer le découpage pour ne jamais couper une phrase ou une section Markdown en deux (ex. découpage par titres `##` ou par paragraphes plutôt qu'un nombre fixe de mots).
- Le compromis entre taille de fenêtre et dilution sémantique lorsque le corpus passera de ~20 à plusieurs centaines de documents.
