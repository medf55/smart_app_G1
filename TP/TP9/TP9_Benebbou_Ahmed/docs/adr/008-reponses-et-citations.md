# ADR 008 : réponses et citations de l'assistant

Date : 16/12/2026 · Auteur : BENEBBOU Ahmed

## Contexte
L'assistant répond à des techniciens à partir de 18 documents. Une réponse fausse peut abîmer une machine ou blesser quelqu'un : il vaut mieux dire « je ne trouve pas » que répondre au hasard. Le LLM (`qwen2.5:1.5b`) est petit et tourne sans carte graphique.

## Options étudiées
1. Nombre de morceaux : avec k = 1, le bon passage est trouvé pour 10 questions sur 15 ; avec k = 3, pour 13 sur 15.
2. Seuil `SCORE_MIN` : sans seuil, toute question part au LLM. À 0,35, « capitale du Maroc » (0,197) et « directeur de l'usine » (0,342) sont écartées en moins d'une seconde. Le seuil ne peut pas monter beaucoup : les questions utiles descendent à 0,433.
3. Citations : laissées libres dans le texte, ou dans un champ `sources` obligatoire, vérifié par le code.

## Décision
- k = 3 et `SCORE_MIN` = 0,35.
- Les citations sont des noms de fichiers, dans un champ `sources` obligatoire ; le code retire celles qui ne font pas partie des morceaux donnés.
- Si aucun morceau ne passe le seuil, si le JSON est invalide ou si aucune source n'est vérifiable, l'assistant répond exactement « Je ne trouve pas la réponse dans les documents. »

## Conséquences
- Le seuil n'arrête pas les questions proches du sujet mais sans réponse : « durée de vie d'une batterie » (0,489) a reçu une réponse fausse.
- Une source vérifiée ne garantit pas une réponse fidèle. L'interface doit inviter le technicien à ouvrir le document cité, surtout pour la sécurité.
- Une réponse prend de 5 à 90 s sur ce PC : acceptable pour une consultation, pas pour une urgence.
- Seuil choisi sur très peu de questions : à revoir avec un jeu de test plus grand, ou si le modèle d'embedding change.
