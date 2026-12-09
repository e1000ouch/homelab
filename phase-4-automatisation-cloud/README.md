# Phase 4 · Automatisation et cloud

**But** : rendre le lab reproductible et mettre la sécurité dans les pipelines.

- **Infrastructure as Code** : Terraform (VM, réseaux) et Ansible (configuration).
- **DevSecOps dans GitHub Actions** : CodeQL, Dependabot, secret scanning, Trivy.
- **Azure** : identités managées, secrets dans Key Vault, recommandations Defender for Cloud.

> Les fichiers d'état Terraform (`*.tfstate`) et les variables sensibles (`*.tfvars`) ne sont jamais commités.

## Livrables
- [ ] Le lab entier recréé par une seule commande
- [ ] Un pipeline GitHub Actions avec 3 analyses de sécurité
- [ ] Write-up : un secret ou une dépendance vulnérable détectés avant la mise en ligne
