# ADR 007 : taille des morceaux pour la recherche dans les documents

Date : 16/12/2026 · Auteur : BENEBBOU Ahmed

## Contexte
L'assistant doit retrouver, dans 17 documents de maintenance, le passage qui répond à la question d'un technicien. Les morceaux trouvés seront ensuite donnés au LLM : ils doivent contenir la réponse et rester courts.

## Options étudiées
Mesures sur les 15 questions de `rag_eval/questions.jsonl`, avec `qwen3-embedding:0.6b`, sur mon PC sans carte graphique :

| Taille, chevauchement | Morceaux | Index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30 mots, 10 | 118 | 182 | 8/15 | 12/15 |
| 60 mots, 15 | 55 | 80 | 8/15 | 13/15 |
| 150 mots, 30 | 22 | 71 | 10/15 | 13/15 |

1. 30 mots : les morceaux perdent leur contexte (souvent, le nom de la machine) ; le moins bon résultat et l'index le plus lent.
2. 60 mots : même hit@3 que 150 mots, avec des textes plus courts pour le LLM, mais le bon passage est moins souvent premier.
3. 150 mots : le meilleur hit@1, l'index le plus rapide, mais trois morceaux font environ 450 mots à lire pour le LLM.

## Décision
150 mots, avec un chevauchement de 30 : le bon passage arrive plus souvent en tête.

## Conséquences
- Les deux questions ratées (chiffons, courroie du compresseur C1) sont dans des documents longs qui abordent plusieurs sujets : un morceau de 150 mots les mélange.
- Découper par titre ou par paragraphe, plutôt que par nombre de mots, serait la prochaine piste.
- 15 questions seulement : une question vaut environ 7 points, et l'écart de hit@1 n'est que de deux questions. Mesure à refaire avec plus de questions.
