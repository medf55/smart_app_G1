# Ticket de sortie · Session 9 (TP7)

**Auteur :** Faris Mohamed · **Groupe :** G1 · **Date :** 02/01/2027

1. **Ce qui fonctionne bien :**
   - Pipeline CI (`.github/workflows/ci.yml` à la racine du dépôt) validé par `tests/test_ci.py` : `working-directory: TP/TP7/TP7_Faris_Mohamed`, `needs: test`, `permissions: packages: write`, publication réservée aux tags `v*`.
   - Middleware de journalisation (`log_requests`), compteurs `/stats`, écriture des prédictions dans `logs/predictions.jsonl` et calcul de dérive `mean_shift` (`0.02 σ` en normal -> exit `0`, `1.54 σ` à `+15 °C` -> exit `1`).
   - `ruff check maintai tests ui` vert et `50 passed` sur `pytest`.

2. **Point de vigilance :**
   - GitHub Actions ignore tout `ci.yml` laissé dans `TP/TP7/.github/workflows/` : il doit toujours vivre à la racine du dépôt.
   - Une moyenne calculée sur tout le journal dilue une dérive récente (`0.76 σ` en cumulé contre `1.54 σ` sur les 50 relevés chauds seuls) : en production, il faudrait une fenêtre glissante.

3. **Prochaine étape (TP8 / S10) :**
   - Intégrer un LLM local (Ollama) avec sortie structurée vérifiée par Pydantic et construire la recherche sémantique (RAG) sur le corpus de maintenance.
