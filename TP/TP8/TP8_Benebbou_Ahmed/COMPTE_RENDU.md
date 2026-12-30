# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** G1  ·  **Membre :** BENEBBOU Ahmed  ·  **Date :** 23/12/2026

---

## 1. Mise en place

Sortie de `ollama list` (Ollama tourne dans un conteneur Docker, sans carte graphique) :

```
NAME                    ID              SIZE
qwen3-embedding:0.6b    ac6da0dfba84    639 MB
qwen2.5:1.5b            65ec06548149    986 MB
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
16 failed, 57 passed, 4 warnings in 133.52s (0:02:13)
```

À la fin du TP :

```
73 passed, 4 warnings in 133.54s (0:02:13)
```

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sans : (à compléter)  ·  Avec : (à compléter)

**Mesure.** Sans schéma imposé : 0 réponse valide sur 5. Avec : 5 sur 5, dès le premier essai.

Sans schéma, le modèle entoure son JSON de trois accents graves, renomme des champs (`symptom`, `urgency`) et écrit le symptôme en texte libre. La seconde chance ne l'a pas aidé : les 5 messages finissent en `ValueError`.

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    urgence: int = Field(ge=1, le=3, description="1 : peut attendre ; 2 : à traiter ; 3 : immédiat")
    temperature_c: float | None = Field(default=None, ge=-20, le=150)


def extraire_incident(message: str, llm: LLM) -> Incident:
    """Demande au LLM de remplir le formulaire ; vérifie ; renvoie l'erreur une fois ; abandonne."""
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for _ in range(2):                          # le premier essai, puis une seule seconde chance
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as err:
            consigne += f"\n\nRéponse invalide : {err.errors()[0]['msg']}. Corrige et renvoie uniquement le JSON."
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sorties avec le schéma, et temps de réponse :

```
la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin                                  5.2 s
{"machine": "la presse 3", "symptome": "vibration", "urgence": 3, "temperature_c": 85.0}
Compresseur C2 : bruit métallique au démarrage, rien d'urgent                              4.0 s
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine                   4.8 s
{"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}
convoyeur 4 à l'arrêt complet, la ligne est bloquée                                        4.1 s
{"machine": "Convoyeur 4", "symptome": "arret", "urgence": 3, "temperature_c": null}
pompe P7 un peu chaude (62 degrés) mais tourne normalement                                 5.3 s
{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}
```

Le tout premier appel a pris 27 s : Ollama chargeait le modèle en mémoire.

Un incident **valide mais faux** :

« la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin » donne `symptome: vibration`. La machine chauffe **et** vibre, mais le formulaire n'a qu'une case : la surchauffe est perdue. Deuxième cas : la pompe P7, « un peu chaude », est classée `autre` au lieu de `surchauffe`. Pydantic accepte les deux, car il vérifie la forme, pas le sens.

## 3. Sprint 2 : chercher par le sens

**Prédiction.** (à compléter)

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    pas = taille - chevauchement
    # On s'arrête dès que le chevauchement couvre la fin : ni mot perdu, ni morceau fait de mots déjà vus
    fin = max(len(mots) - chevauchement, 1)
    return [" ".join(mots[i:i + taille]) for i in range(0, fin, pas)]


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""
    q = normaliser(embed([question]))[0]
    scores = index.vecteurs @ q                 # vecteurs de longueur 1 : le produit est le cosinus
    meilleurs = np.argsort(scores)[::-1][:k]    # argsort va du plus petit au plus grand : on inverse
    return [
        {"source": index.morceaux[i]["source"], "texte": index.morceaux[i]["texte"],
         "score": round(float(scores[i]), 3)}
        for i in meilleurs
    ]
```

Le top 3 de « Que faire si la vibration dépasse 15 mm/s ? » (60 mots, chevauchement 15) :

```
0.667  procedure_vibration.md           # Procédure : vibration anormale Cette procédure s'applique à toutes l...
0.635  procedure_vibration.md           et 15 mm/s, la machine reste en service mais une inspection est progra...
0.577  procedure_vibration.md           dans le registre de maintenance. La remise en service n'est autorisée ...
```

Les mesures :

```
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 105 s
hit@3 = 0.87 (13/15 questions)
hit@1 = 0.53 (8/15 questions)
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 93 s
hit@3 = 0.80 (12/15 questions)
hit@1 = 0.53 (8/15 questions)
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 65 s
hit@3 = 0.87 (13/15 questions)
hit@1 = 0.67 (10/15 questions)
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30, 10 | 118 | 93 | 8/15 | 12/15 |
| 60, 15 | 55 | 105 | 8/15 | 13/15 |
| 150, 30 | 22 | 65 | 10/15 | 13/15 |

L'index de 60 mots a été construit en premier : sa durée comprend le chargement du modèle d'embedding.

Une question ratée :

« Où faut-il jeter les chiffons pleins d'huile ? », avec 150 mots. Le premier résultat (0,433) vient du bon document, `manuel_atelier.md`, mais c'est le morceau suivant : il parle des huiles usagées et des chariots. Le bon morceau, avec le « fût rouge », n'est que 4e (0,327). Il commence par l'air comprimé et l'électricité : la phrase sur les chiffons y pèse peu dans le vecteur. Avec 30 ou 60 mots, cette question est trouvée.

## 4. Décision : l'ADR 007 « taille des morceaux »

Voir `docs/adr/007-taille-des-morceaux.md` : 150 mots, chevauchement 30.

## 5. Questions de compréhension

1. Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?
   Pour pouvoir le remplacer. Les tests passent un faux LLM, immédiat et prévisible. Sinon, la CI appellerait `localhost:11434` sur une machine sans Ollama, et ces tests échoueraient.
2. Le test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` prouve-t-il que le vrai modèle corrige ses erreurs ?
   Non. La deuxième réponse du faux LLM est écrite d'avance : le test prouve que notre code renvoie l'erreur et accepte la correction. Avec le vrai modèle, sans schéma, la seconde chance a échoué 5 fois sur 5.
3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?
   Chaque modèle range les textes dans son propre espace. Le cosinus entre deux vecteurs de modèles différents ne veut rien dire. Changer de modèle oblige à reconstruire l'index.
4. Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?
   Le score seul ne suffit pas : il dépend du modèle et se compare aux autres scores. Avec 150 mots, 0,433 est le meilleur score de la question des chiffons, et le morceau ne contient pas la réponse. Pour la vibration, le meilleur atteint 0,732.

## 6. Le rendu Git

Branche `benebbou` ; pull request https://github.com/medf55/smart_app_G1/pull/4. La CI teste le dossier du TP9.

## 7. Ce qui reste flou

(à compléter)
