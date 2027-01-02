# Ticket de sortie · Session 11 (TP9)

**Auteur :** Faris Mohamed · **Groupe :** G1 · **Date :** 02/01/2027

1. **Ce qui fonctionne bien :**
   - Assistant RAG complet avec balises `<document>`, seuil `SCORE_MIN = 0.35` (2,4 s sur question hors-corpus non pertinente), champ `sources` obligatoire et vérifié, repli `PAS_TROUVE`.
   - API sécurisée (`/v1/question`, `/v1/incident`, `/v1/reindex`) avec rôles `technicien`/`admin` (`401`/`422`/`403`/`200` vérifiés) et `102 passed` sur `pytest` (`ruff` vert).
   - Défense en profondeur : injection retirée à l'indexation (`note_fournisseur_filtres.md`), prix du roulement 6205 (`38 dirhams`) inaccessible au `technicien`, audit M7 propre (aucun `.env` suivi, aucune vraie clé exposée).

2. **Point de vigilance :**
   - Une réponse citée peut être **fausse** : mesuré en direct sur *« Le moteur de la presse est brûlant, faut-il l'arrêter ? »* (`Non.` en citant `rapport_incident_2024_03.md` et `procedure_surchauffe.md`).
   - Le filtre regex `retirer_injections` ne bloque pas les reformulations (ex. en anglais) : d'où l'importance des rôles appliqués en amont et des entrées bornées.

3. **Suites possibles :**
   - Ajouter un contrôle de fidélité des réponses et une capture d'écran manuelle `docs/assistant.png` depuis Streamlit.
   - Renouveler l'authentification GitHub locale pour pousser `main` et les tags `tp7-faris`, `tp8-faris`, `tp9-faris`.
