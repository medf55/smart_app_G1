# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 16/12/2026

---

## 1. Mise en place

Sortie de `ollama list` :

```
NAME                    ID              SIZE
qwen3-embedding:0.6b    ac6da0dfba84    639 MB
qwen2.5:1.5b            65ec06548149    986 MB
```

Ollama tourne dans un conteneur Docker (`ollama/ollama`), sur le processeur, sans carte graphique.

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
16 failed, 57 passed, 4 warnings in 50.88s
```

À la fin du TP : `73 passed, 4 warnings in 49.28s`.

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** (à compléter)

**Mesure.** Sans schéma imposé : 0 réponse valide sur 5. Avec : 5 sur 5.

Sans le schéma, le modèle entoure toujours son JSON de ` ```json `, change le nom des champs (`symptom`, `urgency`) et écrit le symptôme en texte libre.

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    urgence: int = Field(ge=1, le=3, description="1 = peut attendre, 3 = intervention immédiate")
    temperature_c: float | None = Field(default=None, ge=-20, le=150)


def extraire_incident(message: str, llm: LLM) -> Incident:
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for _essai in range(2):
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as e:
            erreur = e.errors()[0]
            champ = ".".join(str(x) for x in erreur["loc"]) or "JSON"
            consigne += f"\n\nRéponse invalide ({champ} : {erreur['msg']}). Renvoie uniquement le JSON corrigé."
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Les réponses avec le schéma, et leur temps :

```
la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin
{"machine":"la presse 3","symptome":"vibration","urgence":3,"temperature_c":85.0}        5.7 s
Compresseur C2 : bruit métallique au démarrage, rien d'urgent
{"machine":"Compresseur C2","symptome":"bruit","urgence":1,"temperature_c":null}         5.1 s
fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine
{"machine":"T1","symptome":"fuite","urgence":2,"temperature_c":null}                     4.6 s
convoyeur 4 à l'arrêt complet, la ligne est bloquée
{"machine":"Convoyeur 4","symptome":"arret","urgence":2,"temperature_c":null}            5.5 s
pompe P7 un peu chaude (62 degrés) mais tourne normalement
{"machine":"Pompe P7","symptome":"autre","urgence":2,"temperature_c":62.0}               5.2 s
```

Le tout premier appel a pris 58 s : Ollama devait d'abord charger le modèle en mémoire.

Un incident **valide mais faux** :

« convoyeur 4 à l'arrêt complet, la ligne est bloquée » donne `urgence: 2`. Toute la ligne est bloquée : l'urgence devrait être 3. Pydantic vérifie que la valeur est entre 1 et 3, pas qu'elle est juste. Autre cas : la pompe P7, « un peu chaude », est classée `autre` au lieu de `surchauffe`.

## 3. Sprint 2 : chercher par le sens

**Prédiction.** (à compléter)

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    morceaux = []
    debut = 0
    while True:
        morceaux.append(" ".join(mots[debut:debut + taille]))
        if debut + taille >= len(mots):          # ce morceau atteint la fin du texte
            return morceaux
        debut += taille - chevauchement


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    vecteur = normaliser(embed([question]))[0]
    scores = index.vecteurs @ vecteur            # longueurs 1 : le produit scalaire est le cosinus
    meilleurs = np.argsort(-scores)[:k]
    return [{**index.morceaux[i], "score": round(float(scores[i]), 3)} for i in meilleurs]
```

```
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 182 s
hit@1 = 0.53 (8/15 questions)
hit@3 = 0.80 (12/15 questions)
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 80 s
hit@1 = 0.53 (8/15 questions)
hit@3 = 0.87 (13/15 questions)
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 71 s
hit@1 = 0.67 (10/15 questions)
hit@3 = 0.87 (13/15 questions)
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30, 10 | 118 | 182 | 8/15 | 12/15 |
| 60, 15 | 55 | 80 | 8/15 | 13/15 |
| 150, 30 | 22 | 71 | 10/15 | 13/15 |

Une question ratée :

« Où faut-il jeter les chiffons pleins d'huile ? », avec 150 mots. La recherche rend bien `manuel_atelier.md` en premier (0,433), mais pas le bon morceau : le découpage coupe la phrase juste avant « les poubelles ordinaires ». Le morceau rendu contient la suite (huiles usagées, copeaux), et celui qui contient « fût rouge » commence par le réseau d'air comprimé : son vecteur mélange plusieurs sujets. Avec 60 mots, cette question est trouvée.

## 4. Décision : l'ADR 007 « taille des morceaux »

Voir `docs/adr/007-taille-des-morceaux.md` : 150 mots, chevauchement 30.

## 5. Questions de compréhension

1. Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ?
   Pour pouvoir le remplacer. Les tests passent un faux LLM, instantané et prévisible. Sinon, la CI de GitHub appellerait `localhost:11434`, où il n'y a pas d'Ollama, et tous ces tests échoueraient.
2. Le test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` prouve-t-il que le vrai modèle corrige ses erreurs ?
   Non. Il prouve que **notre code** renvoie l'erreur et accepte une deuxième réponse valide. La deuxième réponse du faux LLM est écrite d'avance. Pour le vrai modèle, il faut mesurer.
3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?
   Chaque modèle place les textes dans son propre espace. Comparer des vecteurs de deux modèles n'a pas de sens, même s'ils ont la même longueur. Changer de modèle oblige à reconstruire l'index.
4. Un score de 0,40 : est-ce une bonne correspondance ?
   On ne peut pas le dire seul : le score dépend du modèle, et il faut le comparer aux autres. Ici, 0,433 est le meilleur score de la question des chiffons et le morceau ne contient pas la réponse, alors qu'une question bien couverte dépasse 0,7.

## 6. Le rendu Git

Branche `benebbou` ; pull request https://github.com/medf55/smart_app_G1/pull/4. CI verte ; elle teste le dossier du TP9, qui reprend le code et les tests du TP8.

## 7. Ce qui reste flou

(à compléter)
