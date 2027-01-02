# ADR 008 : Réponses sourcées, seuil de pertinence et sécurité du RAG

Date : 02/01/2027 · Auteur : Faris Mohamed (Groupe G1)

## Contexte
L'assistant MaintAI répond en français aux questions de maintenance à partir des documents indexés (TP8) en utilisant un petit modèle local (`qwen2.5:1.5b`). Il doit limiter les hallucinations, refuser de répondre quand le corpus ne contient pas l'information, empêcher toute fuite de documents réservés (`admin`) et résister aux injections de prompt.

## Options étudiées
1. **Répondre librement sans seuil ni vérification de sources** : rapide à écrire, mais répond même aux questions hors corpus (`capitale du Maroc`) et invente des sources.
2. **Seuil `SCORE_MIN` + schéma JSON strict (`sources` obligatoire) + filtrage de rôle avant recherche + nettoyage d'injections** : défense en profondeur simple, rapide (`2.4 s` sur hors-corpus sous le seuil sans appel LLM) et testable avec des faux modèles en CI.

## Décision
Nous retenons **l'option 2** avec les paramètres suivants :
- **`k = 3`** morceaux récupérés (ADR 007 : `150` mots, chevauchement `30`, `hit@3 = 0.87`).
- **`SCORE_MIN = 0.35`** : tout morceau en dessous est écarté avant l'appel au LLM (évite les appels inutiles, mesuré à `2.4 s` sur la question hors corpus *« capitale du Maroc »*).
- **Format des citations** : documents encapsulés dans `<document source="...">...</document>`, champ `sources: list[str]` obligatoire dans `Reponse` (sans valeur par défaut), filtré contre les sources réellement transmises et dédoublonné.
- **Repli (`PAS_TROUVE`)** : renvoyer `"Je ne trouve pas la réponse dans les documents."` avec `sources=[]` si aucun morceau n'atteint `SCORE_MIN`, si le JSON est invalide, ou si aucune source vérifiée ne subsiste.
- **Défense en profondeur** : contrôle d'accès par rôle dans `chercher` (`-np.inf` pour `acces != "tous"` si `role != "admin"`), suppression des phrases d'injection connues dans `retirer_injections` à l'indexation, et limites Pydantic sur `/v1/question` (500 car.) et `/v1/incident` (1000 car.).

## Conséquences
- **Facilite :** l'absence de fuite du contrat fournisseur (`38 dirhams` invisible pour `technicien`), le refus propre hors corpus (`5/5` attendus, `2/2` testés en direct) et la traçabilité des sources.
- **Rend plus difficile :** la détection d'une erreur logique sur une source réelle (ex. réponse `Non.` pourtant citée sur la question du moteur brûlant) et le filtrage d'injections reformulées.
- **À surveiller :** les faux négatifs dus à `SCORE_MIN = 0.35` (ajuster avec plus de questions hors corpus) et l'ajout éventuel d'une évaluation automatique de fidélité.
