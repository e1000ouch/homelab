# Home Lab cybersécurité

Un laboratoire monté chez moi et complété phase par phase, pour passer de la sécurité web (BSCP) à la sécurité d'infrastructure. On construit de bas en haut : réseau, identité, détection, automatisation, et l'IA en dernier.

La règle de chaque phase : **construire, attaquer, défendre, documenter**.

> ⚠️ Ce dépôt ne contient **aucun secret** : pas de mot de passe, de clé privée, de jeton, de fichier `.env` ni d'état Terraform. Les configurations publiées sont nettoyées avant chaque commit.

## Les 5 phases

| Phase | Contenu | Statut |
| --- | --- | --- |
| [1. Réseau et Linux](phase-1-reseau-linux/) | OPNsense, segmentation en zones, serveur Linux durci, WireGuard | 🔜 À démarrer |
| [2. Identité](phase-2-identite-ad/) | Active Directory, attaque et durcissement avec GOAD | ⏳ À venir |
| [3. Détection](phase-3-detection-soc/) | Wazuh + Sysmon, règles de détection, purple team | ⏳ À venir |
| [4. Automatisation et cloud](phase-4-automatisation-cloud/) | Terraform, Ansible, DevSecOps GitHub Actions, Azure | ⏳ À venir |
| [5. IA appliquée](phase-5-ia-appliquee/) | Détection d'anomalies, assistant de triage Wazuh avec l'API Claude | ⏳ À venir |

## Avancement

### Phase 1 · Réseau et Linux
- [ ] Schéma du réseau du lab
- [ ] Tableau des règles du pare-feu, avec la raison de chaque règle
- [ ] Write-up : durcissement d'un serveur Linux, avant / après
- [ ] Accès au lab par WireGuard

### Phase 2 · Identité (Active Directory)
- [ ] Mon AD documenté : structure, GPO, comptes à privilèges
- [ ] Write-up GOAD : 3 attaques, comment les mener et comment les bloquer

### Phase 3 · Détection (SOC)
- [ ] Wazuh qui remonte les journaux de toutes les VM
- [ ] 3 règles de détection, chacune liée à une attaque GOAD
- [ ] Write-up purple team : l'attaque, la trace dans les journaux, l'alerte

### Phase 4 · Automatisation et cloud
- [ ] Le lab entier recréé par une seule commande
- [ ] Un pipeline GitHub Actions avec 3 analyses de sécurité
- [ ] Write-up : un secret ou une dépendance vulnérable détectés avant la mise en ligne

### Phase 5 · IA appliquée
- [ ] Notebook de détection d'anomalies sur mes propres journaux
- [ ] Assistant de triage Wazuh + API Claude, avec le bilan des résumés justes et faux
- [ ] Write-up : une attaque par injection de prompt et comment s'en protéger

## Organisation du dépôt

```
.
├── phase-1-reseau-linux/         # OPNsense, règles, durcissement Linux, WireGuard
├── phase-2-identite-ad/          # Active Directory, GOAD
├── phase-3-detection-soc/        # Wazuh, Sysmon, règles de détection
├── phase-4-automatisation-cloud/ # Terraform, Ansible, pipelines, Azure
├── phase-5-ia-appliquee/         # Détection d'anomalies, assistant de triage
├── writeups/                     # Un write-up par exercice
└── docs/schemas/                 # Schémas d'architecture
```

## Principes de sécurité du lab

- **Isolation** : le lab vulnérable ne touche jamais Internet ni le réseau de la maison. Réseaux internes de l'hyperviseur uniquement, derrière un pare-feu.
- **Snapshots** : un instantané propre de chaque VM avant chaque exercice.
- **Pas de secrets dans Git** : voir le [`.gitignore`](.gitignore).
