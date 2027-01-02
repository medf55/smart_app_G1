# ADR 007 : Choix de la taille des morceaux (chunking) pour le RAG

Date : 02/01/2027 · Auteur : Faris Mohamed (Groupe G1)

## Contexte
L'index sémantique de MaintAI (`qwen3-embedding:0.6b`, vecteurs de dimension 1024) découpe les documents Markdown du dossier `corpus/` avant de calculer les embeddings. Il faut choisir un couple `(taille, chevauchement)` qui maximise la qualité de recherche (`hit@1`, `hit@3`) tout en restant rapide à indexer sur CPU.

## Options étudiées (mesures réelles sur 15 questions)
1. **30 mots, chevauchement 10** : 118 morceaux, 48 s, `hit@1 = 0.53` (8/15), `hit@3 = 0.80` (12/15). Trop fragmenté : des phrases/informations utiles sont séparées.
2. **60 mots, chevauchement 15** : 55 morceaux, 36 s, `hit@1 = 0.53` (8/15), `hit@3 = 0.87` (13/15). Bon `hit@3`, mais `hit@1` encore moyen.
3. **150 mots, chevauchement 30** : 22 morceaux, 28 s, `hit@1 = 0.67` (10/15), `hit@3 = 0.87` (13/15). Meilleur `hit@1`, égalité sur le meilleur `hit@3`, index plus compact et plus rapide à construire.

## Décision
Nous retenons **150 mots avec un chevauchement de 30 mots** (option 3) pour la suite du projet (TP9).

## Conséquences
- **Facilite :** un meilleur classement dès le premier résultat (`hit@1 = 0.67`), une indexation plus rapide (`28 s` contre `48 s`), et un contexte plus complet envoyé au LLM.
- **Rend plus difficile :** le ciblage d'une information courte située à la frontière de deux morceaux (observé sur la question des chiffons pleins d'huile / `fût rouge`) et une légère augmentation de la taille des prompts envoyés au LLM.
- **À surveiller :** réévaluer `(taille, chevauchement)` ou passer à un découpage par paragraphes/sections Markdown si le corpus s'agrandit nettement.
