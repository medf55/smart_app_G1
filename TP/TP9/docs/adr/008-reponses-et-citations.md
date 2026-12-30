# ADR 008 : réponses et citations de l'assistant

Date : 30/12/2026 · Auteurs : Salaheddine El Assassi, [À compléter]

## Contexte
L'assistant répond aux techniciens à partir des documents de l'atelier, avec un petit modèle local (`qwen2.5:1.5b`).
Il peut se tromper : il faut choisir ce qu'il lit, comment il cite, et ce qu'il dit quand il ne sait pas.

## Options étudiées
Mesures du 30/12/2026, rôle technicien, morceaux de 150 mots, réponses jugées à la main (verdicts à valider).
Un abandon est une réponse « Je ne trouve pas ».

| Réglage | Questions | Justes | Fausses mais citées | Abandons |
|---|---|---|---|---|
| k = 1 | 15 du corpus | 6 | 5 | 4 |
| k = 3 | 15 du corpus | 10 | 2 | 3 |

Sur les 5 questions hors corpus (k = 3), « Je ne trouve pas » : 3 fois avant le filtre des rôles, 4 fois après.

Meilleur cosinus de chaque question : de 0,414 à 0,735 pour le corpus ; de 0,196 à 0,622 hors corpus
(0,619 après le filtre des rôles). Les deux familles se chevauchent.

1. **k = 1** : consigne plus courte, mais tout dépend du premier morceau. Exemple dangereux : pour la vibration, la
   réponse autorise la remise en service sous 15 mm/s, alors que la procédure dit 7 mm/s.
2. **k = 3** : 4 bonnes réponses de plus, et le modèle peut croiser plusieurs documents. Il peut aussi citer le mauvais.
   Le temps moyen change peu : 6,1 s contre 5,4 s (6,1 s comprend une première réponse à 13,7 s).
3. **SCORE_MIN = 0,45** : écarterait deux questions du corpus (0,414 et 0,434), dont une bien répondue. Après le
   filtre des rôles, il arrêterait une question hors corpus de plus (le prix, 0,394), mais le LLM la refuse déjà.
4. **SCORE_MIN = 0,35** : sous la plus faible question du corpus ; arrête 2 des 5 questions hors corpus sans appeler le LLM.
5. **Citations écrites dans le texte de la réponse** : naturelles à lire, mais difficiles à vérifier par le code. Non mesuré.
6. **Citations dans un champ `sources` obligatoire** : une liste de noms de fichiers que le code compare à ceux envoyés.

## Décision
- **k = 3** : plus de réponses justes et moins de fausses.
- **SCORE_MIN = 0,35** : il écarte seulement les questions sans rapport. Aucun seuil ne sépare les deux familles.
- **Citations** : champ `sources` obligatoire, noms des documents. Le code retire les noms non fournis et les doublons.
- **Rien de trouvé** : la réponse est exactement « Je ne trouve pas la réponse dans les documents. » dans quatre cas :
  aucun morceau au-dessus du seuil (le LLM n'est pas appelé), JSON invalide, aucune source valable, ou le LLM le dit.
  Pour un technicien, mieux vaut un abandon qu'une réponse inventée.

## Conséquences
- Une source citée prouve que le document a été envoyé, pas que la phrase est vraie : le technicien doit ouvrir le document.
- La vérification protège déjà : la réponse « le moteur ne doit pas être arrêté », avec une source illisible, a été bloquée.
- Deux échecs viennent de la recherche : les passages « fût rouge » et « 14 avril » étaient dans un morceau voisin, non
  envoyé. Découper par titre ou par phrase est la première piste (suite de l'ADR 007).
- Quand le LLM dit lui-même « Je ne trouve pas », il cite parfois des documents : l'interface affiche alors des sources
  inutiles. À corriger plus tard.
- 15 + 5 questions, c'est peu : un écart d'une question ne prouve rien. Refaire la mesure si le modèle, le corpus ou le
  découpage change.
