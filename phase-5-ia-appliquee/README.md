# Phase 5 · IA appliquée

**But** : appliquer l'IA sur les fondations des phases 1 à 4, et apprendre à sécuriser l'IA elle-même.

- **Détection d'anomalies** : un modèle Python (par exemple Isolation Forest avec scikit-learn) entraîné sur les journaux Wazuh, avec un bilan honnête des faux positifs et des attaques manquées.
- **Projet phare : assistant de triage Wazuh avec l'API Claude**. Pour chaque alerte : un résumé en français, une gravité estimée et justifiée, la technique MITRE ATT&CK probable, les vérifications à faire, et un récapitulatif quotidien.
- **Sécurité de l'IA** : injection de prompt et abus des outils d'un LLM (PortSwigger, « Web LLM attacks »).

> La clé d'API n'est jamais commitée : elle est lue depuis une variable d'environnement. L'IA assiste l'analyste, elle ne décide pas à sa place.

## Livrables
- [ ] Notebook de détection d'anomalies sur mes propres journaux
- [ ] Assistant de triage Wazuh + API Claude, avec le bilan des résumés justes et faux
- [ ] Write-up : une attaque par injection de prompt et comment s'en protéger
