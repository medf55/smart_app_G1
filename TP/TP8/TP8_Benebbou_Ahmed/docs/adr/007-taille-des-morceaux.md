# ADR 007 : taille des morceaux pour la recherche dans les documents

Date : 23/12/2026 · Auteur : BENEBBOU Ahmed

## Contexte
Un technicien pose une question avec ses mots ; MaintAI doit retrouver le bon passage parmi 17 documents (2367 mots). En séance 11, un LLM lira les 3 morceaux trouvés pour rédiger la réponse : ils doivent contenir la réponse, sans être trop longs à lire.

## Options étudiées
Mesures sur les 15 questions de `rag_eval/questions.jsonl`, avec `qwen3-embedding:0.6b`, sans carte graphique :

| Taille, chevauchement | Morceaux | Index (s) | hit@1 | hit@3 | Mots lus par le LLM (k = 3) |
|---|---|---|---|---|---|
| 30, 10 | 118 | 93 | 8/15 | 12/15 | 90 au plus |
| 60, 15 | 55 | 105 | 8/15 | 13/15 | 180 au plus |
| 150, 30 | 22 | 65 | 10/15 | 13/15 | 450 au plus |

1. 30 mots : le moins à lire, mais le moins bon hit@3. La question et sa réponse se retrouvent dans deux morceaux différents.
2. 60 mots : le même hit@3 que 150 mots, avec 2,5 fois moins de texte, mais le bon passage est moins souvent en tête.
3. 150 mots : le meilleur hit@1 et l'index le plus rapide, mais beaucoup de texte à lire.

## Décision
150 mots, avec un chevauchement de 30. Le bon passage est plus souvent premier, et une procédure tient presque entière dans un morceau : le LLM verra le seuil et la consigne ensemble.

## Conséquences
- Coût en séance 11 : jusqu'à 450 mots à lire par question, au lieu de 180 avec 60 mots. Sans carte graphique, la réponse sera plus lente.
- Un morceau long mélange plusieurs sujets. C'est la cause des deux questions ratées (chiffons huileux, courroie du compresseur C1) : le bon morceau n'arrive que 4e.
- Si les réponses sont trop lentes, revenir à 60 mots : le hit@3 est le même.
- L'écart de hit@1 ne porte que sur 2 questions sur 15. Il faudra le vérifier avec plus de questions.
