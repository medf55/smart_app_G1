# Ticket de sortie · Session 10 (TP8)

**Auteur :** Faris Mohamed · **Groupe :** G1 · **Date :** 02/01/2027

1. **Ce qui fonctionne bien :**
   - Extraction structurée d'incidents (`Incident` + `extraire_incident`) avec retry unique sur `ValidationError` : sans schéma `0/5` valides avec `qwen2.5:1.5b`, avec schéma `5/5` valides (~5,7 à 6,3 s/message sur CPU).
   - Indexation et recherche sémantique (`decouper`, `chercher`) avec `qwen3-embedding:0.6b` : `73 passed` sur `pytest` et `ruff` propre.
   - Comparaison mesurée : `(150, 30)` retenu dans l'ADR 007 (`hit@1 = 0.67`, `hit@3 = 0.87`, 28 s, 22 morceaux).

2. **Point de vigilance :**
   - Une sortie JSON valide ne garantit pas qu'elle est juste métier (ex. `pompe P7` : `urgence: 2` alors qu'elle tourne normalement).
   - Un découpage fixe en mots peut encore couper juste avant un détail crucial (`fût rouge` sur `manuel_atelier.md`).

3. **Prochaine étape (TP9 / S11) :**
   - Générer des réponses sourcées avec seuil `SCORE_MIN`, exposer `/v1/question`, `/v1/incident` et `/v1/reindex` avec rôles (`technicien`/`admin`), et défendre le RAG contre les injections de prompt.
