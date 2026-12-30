# Ticket de sortie · Séance 10

**Nom :** BENEBBOU Ahmed · **Groupe :** G1

### 1. Pydantic accepte la réponse du LLM. L'incident est-il forcément juste ? Pourquoi ?

Non. Pydantic vérifie la forme : les champs, les types, les valeurs autorisées. Il ne compare pas la réponse au message. Exemple obtenu : « la presse 3 chauffe, 85 °C, et vibre fort » donne `symptome: vibration`. C'est valide, mais incomplet : la surchauffe a disparu, car le formulaire n'a qu'une case.

### 2. Pourquoi le LLM est-il un paramètre de `extraire_incident` ?

Pour pouvoir le remplacer sans toucher au reste du code. En service, on passe `ollama_incident` ; dans les tests et la CI, un faux LLM, immédiat et sans réseau. Passer à une API payante ne changerait qu'une fonction.

### 3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?

Chaque modèle range les textes dans son propre espace. Le cosinus entre deux vecteurs de modèles différents ne veut rien dire, même s'ils ont la même longueur. Changer de modèle oblige à reconstruire l'index.

### 4. Qu'est-ce qui reste flou pour vous ?

(à compléter)
