# Phase 1 · Réseau et Linux

**But** : un réseau d'entreprise miniature, découpé en zones, avec un serveur Linux durci. C'est la base sur laquelle tout le reste se branche.

- **Pare-feu** : OPNsense au centre, qui découpe le lab en zones (postes, serveurs, DMZ, zone d'attaque Kali).
- **Filtrage** : tout interdit par défaut, ouverture des seuls flux nécessaires.
- **Serveur Linux durci** : SSH par clé uniquement, comptes séparés, sudo limité, nftables, mises à jour automatiques, journaux centralisés.
- **VPN** : WireGuard pour accéder au lab à distance sans rien exposer.

## Documentation

| Document | Contenu |
| --- | --- |
| [architecture.md](architecture.md) | Zones, schéma, réseaux VMware, plan d'adressage, logique du filtrage, rôle de WireGuard, budget RAM |
| [regles-pare-feu.md](regles-pare-feu.md) | Chaque règle OPNsense avec sa raison, et les tests pour les vérifier |
| [installation.md](installation.md) | L'installation dans l'ordre, avec un test et un snapshot à chaque étape |

## Livrables
- [ ] Schéma du réseau du lab
- [ ] Tableau des règles du pare-feu, avec la raison de chaque règle
- [ ] Write-up : durcissement d'un serveur Linux, avant / après
- [ ] Accès au lab par WireGuard
