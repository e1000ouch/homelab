# Phase 1 · Règles du pare-feu OPNsense

Chaque règle a une **raison**. Si on ne sait pas dire pourquoi une règle existe, elle ne devrait pas exister.

Rappels (voir [architecture.md](architecture.md#6-la-logique-des-règles-de-pare-feu-résumé)) :
- tout est bloqué par défaut ;
- une règle s'applique au trafic qui **entre** dans OPNsense par cette interface, donc qui part de cette zone ;
- la première règle qui correspond gagne, de haut en bas ;
- les réponses aux connexions autorisées reviennent automatiquement (pare-feu *stateful*).

## Alias à créer d'abord

`Firewall > Aliases`. Un alias est un nom donné à un groupe d'adresses ou de ports. Les règles deviennent lisibles, et on modifie un seul endroit quand le réseau change.

| Alias | Type | Contenu | Usage |
| --- | --- | --- | --- |
| `PRIVE` | Network(s) | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Tous les réseaux privés : sert à dire « Internet = tout sauf PRIVE » |
| `LAB` | Network(s) | `10.10.0.0/16` | Toutes les zones du lab |
| `SRV_DMZ_WEB` | Host(s) | `10.10.30.10` | Le serveur web Debian |
| `PORTS_WEB` | Port(s) | `80`, `443` | HTTP et HTTPS |
| `PORTS_ADMIN_FW` | Port(s) | `443`, `22` | Interface web et SSH d'OPNsense |

Dans les tableaux ci-dessous, `!PRIVE` veut dire « destination qui n'est **pas** dans PRIVE », c'est-à-dire Internet (case *Invert* cochée dans OPNsense).

## WAN

Réglages de l'interface (`Interfaces > WAN`) :
- **Block private networks : décoché.** Piège classique : le WAN est sur VMnet8, un réseau privé (`192.168.x.x`). Laissé coché, OPNsense bloque ton PC, qui vient lui aussi d'une adresse privée, et WireGuard ne marche jamais.
- **Block bogon networks : coché.** Les adresses « bogon » ne devraient jamais exister sur Internet.

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | UDP | any | WAN address | 51820 | Seule porte d'entrée du lab : le tunnel WireGuard. Tout le reste est bloqué par défaut. |

## MGMT (l'interface « LAN » d'origine d'OPNsense, renommée)

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| — | Pass | TCP | any | This Firewall | 443, 22 | *Anti-lockout*, règle automatique d'OPNsense : on ne peut pas se couper soi-même l'accès à l'interface web. |
| 1 | Pass | any | MGMT net | any | any | Le réseau d'administration a le droit d'aller partout. C'est acceptable parce qu'il n'y a que ton PC dedans, et seulement le temps de mettre en place WireGuard. |

## WG (interface WireGuard)

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP | WG net | This Firewall | `PORTS_ADMIN_FW` | Administrer OPNsense à travers le tunnel. |
| 2 | Pass | any | WG net | `LAB` | any | L'administrateur connecté au VPN atteint toutes les zones (SSH vers la DMZ, etc.). |
| — | (défaut : bloqué) | | WG net | Internet | | Le tunnel ne sert pas à sortir sur Internet : côté client, AllowedIPs ne contient que `10.10.0.0/16`. |

## LAN (postes, vide en phase 1)

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP/UDP | LAN net | LAN address | 53 | Résolution DNS par OPNsense (Unbound). |
| 2 | Pass | UDP | LAN net | LAN address | 123 | Heure (NTP). Une heure juste est indispensable pour les journaux, et pour Kerberos en phase 2. |
| 3 | Pass | TCP | LAN net | `SRV_DMZ_WEB` | `PORTS_WEB` | Les employés consultent le site web de l'entreprise. |
| 4 | Block (log) | any | LAN net | `PRIVE` | any | Les postes n'ont accès à aucune autre zone interne. Placée **avant** la règle Internet, sinon la règle 5 laisserait passer. |
| 5 | Pass | any | LAN net | `!PRIVE` | any | Accès à Internet. |

En phase 2, on ajoutera au-dessus de la règle 4 les flux vers le contrôleur de domaine (DNS, Kerberos 88, LDAP 389, SMB 445…).

## SERVEURS (vide en phase 1)

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP/UDP | SERVEURS net | SERVEURS address | 53 | DNS. |
| 2 | Pass | UDP | SERVEURS net | SERVEURS address | 123 | NTP. |
| 3 | Block (log) | any | SERVEURS net | `PRIVE` | any | Un serveur interne n'initie pas de connexion vers les autres zones. S'il le fait, c'est suspect : on journalise. |
| 4 | Pass | TCP | SERVEURS net | `!PRIVE` | `PORTS_WEB` | Mises à jour uniquement (HTTP/HTTPS). Pas d'accès Internet libre pour un serveur. |

## DMZ

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP/UDP | DMZ net | DMZ address | 53 | DNS. |
| 2 | Pass | UDP | DMZ net | DMZ address | 123 | NTP. |
| 3 | Block (log) | any | DMZ net | `PRIVE` | any | **La règle la plus importante de la phase.** Si le serveur web est piraté, l'attaquant ne peut pas rebondir vers les zones internes ni vers l'interface d'OPNsense. |
| 4 | Pass | TCP | DMZ net | `!PRIVE` | `PORTS_WEB` | Mises à jour (apt). Un attaquant ne peut pas ouvrir un *reverse shell* sur un port exotique, ce qui complique son travail. |

## ATTAQUE

| # | Action | Proto | Source | Destination | Port | Raison |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP/UDP | ATTAQUE net | ATTAQUE address | 53 | DNS. |
| 2 | Pass | any | ATTAQUE net | DMZ net | any | Kali a le droit d'attaquer la DMZ, c'est sa cible de la phase 1. |
| 3 | Block (log) | any | ATTAQUE net | `PRIVE` | any | Kali ne touche ni LAN, ni SERVEURS, ni MGMT, ni l'interface d'OPNsense. Les journaux de cette règle montrent ce que Kali a tenté. |
| 4 | Pass | any | ATTAQUE net | `!PRIVE` | any | Mises à jour de Kali et téléchargement d'outils. |

En phase 2 : ajouter au-dessus de la règle 3 une règle `ATTAQUE net → LAN net, SERVEURS net` pour attaquer l'AD.

## Vérifier que les règles marchent

Une règle non testée est une supposition. Depuis chaque machine, tester ce qui doit passer **et** ce qui doit être bloqué :

| Depuis | Test | Résultat attendu |
| --- | --- | --- |
| Kali | `curl http://10.10.30.10` | ✅ page nginx |
| Kali | `nmap -sS 10.10.30.10` | ✅ ports visibles |
| Kali | `curl -k https://10.10.66.1` (GUI OPNsense) | ❌ délai dépassé |
| Kali | `ping 10.10.99.10` | ❌ |
| Kali | `apt update` | ✅ |
| Debian DMZ | `apt update` | ✅ |
| Debian DMZ | `ping 10.10.66.100` (Kali) | ❌ (la règle 3 de la DMZ) |
| Debian DMZ | `curl http://example.com:8080` | ❌ (port non autorisé) |
| PC via WireGuard | `ssh admin@10.10.30.10` | ✅ |
| PC via WireGuard | `https://10.10.200.1` | ✅ interface OPNsense |

Pour chaque test bloqué, aller voir `Firewall > Log Files > Live View` : la ligne rouge doit afficher le nom de la règle qui a bloqué. C'est la preuve à mettre dans le write-up.
