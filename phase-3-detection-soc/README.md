# Phase 3 · Détection et SOC

**But** : voir mes propres attaques dans les journaux et apprendre à les détecter (purple team : j'attaque avec GOAD, je défends avec un SIEM).

- **SIEM** : Wazuh sur une VM Linux, agents sur les machines Windows et Linux.
- **Journaux Windows** : Sysmon avec une configuration reconnue.
- **Exercice** : rejouer les attaques de la phase 2, écrire une règle de détection pour chacune et vérifier qu'elle se déclenche.

## Livrables
- [ ] Wazuh qui remonte les journaux de toutes les VM
- [ ] 3 règles de détection, chacune liée à une attaque GOAD
- [ ] Write-up purple team : l'attaque, la trace dans les journaux, l'alerte
