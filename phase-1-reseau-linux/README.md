# Phase 1 · Réseau et Linux

**But** : un réseau d'entreprise miniature, découpé en zones, avec un serveur Linux durci. C'est la base sur laquelle tout le reste se branche.

- **Pare-feu** : OPNsense au centre, qui découpe le lab en zones (postes, serveurs, DMZ, zone d'attaque Kali).
- **Filtrage** : tout interdit par défaut, ouverture des seuls flux nécessaires.
- **Serveur Linux durci** : SSH par clé uniquement, comptes séparés, sudo limité, nftables, mises à jour automatiques, journaux centralisés.
- **VPN** : WireGuard pour accéder au lab à distance sans rien exposer.

## Livrables
- [ ] Schéma du réseau du lab
- [ ] Tableau des règles du pare-feu, avec la raison de chaque règle
- [ ] Write-up : durcissement d'un serveur Linux, avant / après
- [ ] Accès au lab par WireGuard
