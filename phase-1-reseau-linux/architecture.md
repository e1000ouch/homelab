# Phase 1 · Architecture du réseau du lab

Ce document explique **comment le lab est découpé et pourquoi**. Il est écrit pour être relu plus tard : chaque choix est justifié.

- Règles du pare-feu détaillées : [regles-pare-feu.md](regles-pare-feu.md)
- Installation pas à pas : [installation.md](installation.md)

---

## 1. L'idée en une phrase

On reproduit **une petite entreprise** dans un seul PC : plusieurs réseaux séparés (les « zones »), et **un pare-feu OPNsense au milieu** par lequel tout le trafic entre zones est obligé de passer. Comme il est le seul point de passage, c'est lui qui décide qui a le droit de parler à qui.

Sans pare-feu, toutes les machines seraient sur le même réseau : une machine compromise pourrait attaquer toutes les autres directement. Avec des zones, une machine compromise reste coincée dans sa zone, sauf si une règle l'autorise à sortir. C'est ce qu'on appelle la **segmentation**.

## 2. Le schéma

```mermaid
flowchart TB
    INTERNET(("Internet"))
    BOX["Box Internet<br/>réseau de la maison"]
    PC["PC Windows (hôte VMware)<br/>+ client WireGuard"]
    NAT["VMnet8 · NAT VMware<br/>WAN du lab"]

    INTERNET --- BOX --- PC
    PC --- NAT

    subgraph LAB["Réseaux internes VMware (host-only, sans DHCP VMware)"]
        direction TB
        FW{{"OPNsense<br/>pare-feu / routeur<br/>DHCP · DNS · WireGuard"}}

        subgraph MGMT["MGMT · VMnet19 · 10.10.99.0/24"]
            HOSTADP["Carte virtuelle de l'hôte<br/>10.10.99.10 (temporaire)"]
        end
        subgraph LAN["LAN postes · VMnet10 · 10.10.10.0/24"]
            CLI["vide en phase 1<br/>(clients Windows en phase 2)"]
        end
        subgraph SRV["SERVEURS · VMnet11 · 10.10.20.0/24"]
            SRVF["vide en phase 1<br/>(DC AD en phase 2, Wazuh en phase 3)"]
        end
        subgraph DMZ["DMZ · VMnet12 · 10.10.30.0/24"]
            DEB["Debian 13 durci<br/>nginx · 10.10.30.10"]
        end
        subgraph ATK["ATTAQUE · VMnet13 · 10.10.66.0/24"]
            KALI["Kali Linux<br/>10.10.66.x (DHCP)"]
        end
    end

    NAT --- FW
    FW --- MGMT
    FW --- LAN
    FW --- SRV
    FW --- DMZ
    FW --- ATK
    PC -.->|"tunnel WireGuard<br/>10.10.200.0/24 · UDP 51820"| FW
```

## 3. Les zones et leur rôle

| Zone | Rôle dans « l'entreprise » | Qui y vit | Niveau de confiance |
| --- | --- | --- | --- |
| **WAN** | La sortie vers Internet | La carte « extérieure » d'OPNsense | Aucune : tout ce qui arrive de là est suspect |
| **MGMT** (administration) | Le réseau d'où l'on administre le pare-feu | Ton PC, au début seulement | Très haute, donc très restreinte |
| **LAN** (postes) | Les ordinateurs des employés | Rien en phase 1, des clients Windows en phase 2 | Moyenne |
| **SERVEURS** | Les serveurs internes, jamais exposés | Rien en phase 1, le contrôleur de domaine AD (phase 2) et Wazuh (phase 3) | Haute : ce sont les joyaux |
| **DMZ** | Les serveurs qu'on « expose » (site web) | Le serveur Debian durci | Faible : on part du principe qu'il sera attaqué |
| **ATTAQUE** | Le poste de l'attaquant | Kali | Nulle : on l'enferme |
| **WG** (WireGuard) | L'accès à distance de l'administrateur | Ton PC (ou ton portable) via le tunnel | Haute, mais authentifiée par clé |

Pourquoi une **DMZ** ? Un serveur web est fait pour recevoir des connexions de l'extérieur, donc c'est la machine la plus susceptible d'être piratée. On la met dans une zone à part et on interdit à la DMZ d'ouvrir des connexions vers les zones internes. Si le site web tombe, l'attaquant est bloqué dans la DMZ au lieu d'atterrir à côté du contrôleur de domaine.

Pourquoi une zone **ATTAQUE** séparée ? Kali sert à attaquer, mais on veut **choisir ses cibles**. En phase 1, Kali n'a le droit de toucher que la DMZ. En phase 2, on ouvrira LAN et SERVEURS pour attaquer l'AD. Ouvrir et fermer ces accès, c'est exactement l'exercice.

Pourquoi des zones **vides** (LAN, SERVEURS) dès maintenant ? Parce qu'ajouter une carte réseau à OPNsense plus tard est pénible (réassignation des interfaces). On les crée tout de suite, avec leurs règles de base, et les phases 2 et 3 n'ont plus qu'à brancher leurs VM.

## 4. Comment VMware crée ces réseaux (les VMnet)

Dans VMware Workstation, un **VMnet** est un switch virtuel. Brancher la carte réseau d'une VM sur VMnet12, c'est comme brancher son câble sur le switch « DMZ ». Il existe trois types :

| Type | Ce que ça fait | Usage dans le lab |
| --- | --- | --- |
| **Bridged** (VMnet0) | La VM apparaît directement sur le réseau de la maison, comme un vrai PC | ❌ Pas utilisé : le lab ne doit pas toucher le réseau de la maison |
| **NAT** (VMnet8) | VMware partage l'accès Internet de ton PC, la VM est cachée derrière | ✅ WAN d'OPNsense |
| **Host-only** (VMnet1, 2…19) | Un switch privé, sans accès Internet. On peut choisir si l'hôte Windows y a une carte ou non | ✅ Toutes les zones internes |

Deux réglages importants dans le **Virtual Network Editor** pour chaque VMnet interne :

1. **Décocher « Use local DHCP service »** : c'est OPNsense qui distribue les adresses, pas VMware. Deux serveurs DHCP sur le même réseau, c'est des adresses au hasard et des heures de débogage.
2. **Décocher « Connect a host virtual adapter »**, sauf sur VMnet19 (MGMT) au début. Si Windows avait une carte dans chaque zone, ton PC serait un pont qui contourne le pare-feu : toute la segmentation tomberait.

Le trajet d'un paquet de Kali vers Internet donne une bonne image : Kali → VMnet13 → OPNsense (vérifie les règles de la zone ATTAQUE) → VMnet8 → NAT VMware → carte réseau de ton PC → box → Internet.

## 5. Le plan d'adressage

Logique retenue : tout le lab est dans `10.10.0.0/16`, et **le troisième octet indique la zone**. Le pare-feu est toujours en `.1`. On reconnaît une zone d'un coup d'œil dans les journaux.

| Zone | VMnet | Réseau | Passerelle (OPNsense) | DHCP | IP fixes |
| --- | --- | --- | --- | --- | --- |
| WAN | VMnet8 (NAT) | attribué par VMware (ex. `192.168.x.0/24`) | IP WAN fixée à la main (ex. `.10`) | — | — |
| LAN | VMnet10 | `10.10.10.0/24` | `10.10.10.1` | `.100` à `.199` | `.2` à `.99` |
| SERVEURS | VMnet11 | `10.10.20.0/24` | `10.10.20.1` | aucun | toutes (un serveur a une IP fixe) |
| DMZ | VMnet12 | `10.10.30.0/24` | `10.10.30.1` | aucun | Debian : `10.10.30.10` |
| ATTAQUE | VMnet13 | `10.10.66.0/24` | `10.10.66.1` | `.100` à `.199` | — |
| MGMT | VMnet19 | `10.10.99.0/24` | `10.10.99.1` | aucun | hôte Windows : `10.10.99.10` |
| WG (tunnel) | — | `10.10.200.0/24` | `10.10.200.1` | — | PC : `10.10.200.2`, portable : `.3` |

Pourquoi `10.10.x.x` et pas `192.168.1.x` ? Parce que ta box utilise très probablement `192.168.1.0/24` ou `192.168.0.0/24`. Si le lab utilisait le même réseau, ton PC ne saurait plus où envoyer les paquets, en particulier à travers le VPN. Un plan distinct évite tout chevauchement.

Le **WAN** prend une IP fixe dans le réseau VMnet8 (regarder le sous-réseau dans le Virtual Network Editor, la passerelle NAT de VMware est en `.2`). Une IP fixe est nécessaire parce que le client WireGuard doit savoir où joindre le pare-feu.

## 6. La logique des règles de pare-feu (résumé)

Le détail, règle par règle, est dans [regles-pare-feu.md](regles-pare-feu.md). Les quatre principes à retenir :

1. **Tout est interdit par défaut.** On n'ouvre que ce qui a une raison d'exister, et chaque règle a sa raison écrite.
2. **Les règles s'appliquent à l'entrée de l'interface.** Une règle sur l'interface DMZ concerne le trafic qui *part de* la DMZ. Pour savoir si Kali peut joindre le serveur web, on regarde les règles de l'interface ATTAQUE.
3. **La première règle qui correspond gagne.** L'ordre compte : les blocages spécifiques se placent au-dessus des autorisations larges.
4. **Le pare-feu est « stateful ».** Si Kali a le droit d'ouvrir une connexion vers la DMZ, la réponse du serveur revient automatiquement. Pas besoin d'une règle dans l'autre sens. Mais le serveur, lui, ne peut pas *ouvrir* une connexion vers Kali.

La matrice des flux autorisés en phase 1 :

| De ↓ / Vers → | Internet | MGMT | LAN | SERVEURS | DMZ | ATTAQUE | OPNsense (GUI/SSH) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **MGMT** | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| **WG** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **LAN** | ✅ | ❌ | — | ⏳ phase 2 | ✅ web (80/443) | ❌ | ❌ |
| **SERVEURS** | ✅ mises à jour (80/443) | ❌ | ❌ | — | ❌ | ❌ | ❌ |
| **DMZ** | ✅ mises à jour (80/443) | ❌ | ❌ | ❌ | — | ❌ | ❌ |
| **ATTAQUE** | ✅ | ❌ | ❌ ⏳ | ❌ ⏳ | ✅ tout | — | ❌ |
| **WAN** | — | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ sauf WireGuard UDP 51820 |

Toutes les zones ont en plus le droit d'interroger le DNS (53) et l'heure (NTP, 123) d'OPNsense. ⏳ = s'ouvrira en phase 2.

## 7. À quoi sert WireGuard ici

WireGuard est un **VPN** : il crée un tunnel chiffré entre un appareil et le pare-feu. Une fois connecté, l'appareil se comporte comme s'il était branché dans le lab, sur le réseau `10.10.200.0/24`.

Il répond à deux besoins :

1. **Administrer le lab sans carte « magique ».** Au début, ton PC a une carte dans MGMT pour configurer OPNsense. C'est pratique mais c'est un raccourci. Une fois WireGuard en place, on supprime cette carte : la seule porte d'entrée dans le lab devient le tunnel, authentifié par clé. C'est la façon de faire en entreprise : l'administration passe par un VPN, jamais par une interface exposée.
2. **Accéder au lab à distance** (depuis un portable, ailleurs). Il suffit d'ouvrir un seul port UDP. WireGuard ne répond à aucun paquet qui n'est pas signé par une clé connue : vu de l'extérieur, le port semble fermé. On n'expose donc ni l'interface web ni SSH.

Les notions WireGuard à comprendre :

| Notion | Explication |
| --- | --- |
| **Paire de clés** | Chaque côté a une clé privée (secrète, ne quitte jamais la machine, **jamais dans Git**) et une clé publique (qu'on donne à l'autre côté). C'est comme SSH par clé. |
| **Instance** (côté OPNsense) | Le « serveur » : écoute sur UDP 51820, adresse `10.10.200.1/24`. |
| **Peer** | Un client autorisé : sa clé publique et l'IP qu'il a dans le tunnel (`10.10.200.2/32`). |
| **Endpoint** | L'adresse où le client joint le serveur : l'IP WAN d'OPNsense. |
| **AllowedIPs** (côté client) | Ce qui passe dans le tunnel. On met `10.10.0.0/16` : seul le trafic vers le lab passe par le VPN, la navigation normale reste en dehors (*split tunnel*). |

## 8. Budget RAM (16 Go, sans mise à niveau)

Windows, le navigateur et VMware gardent environ **6 Go** pour eux. Il reste environ **10 Go** pour les VM. La phase 1 en utilise 6, on a de la marge.

| VM | RAM | vCPU | Disque (NVMe) | Pourquoi ce dimensionnement |
| --- | --- | --- | --- | --- |
| OPNsense | 2 Go | 2 | 32 Go | Le cœur du lab, il doit être stable. Il consomme environ 1 Go en pratique. |
| Debian 13 DMZ (sans interface graphique) | 1 Go | 1 | 20 Go | Un serveur en ligne de commande avec nginx tient largement dans 512 Mo. |
| Kali (XFCE) | 3 Go | 2 | 60 Go | L'interface graphique et les outils (Burp, navigateur) sont gourmands. On peut descendre à 2 Go. |
| **Total phase 1** | **6 Go** | 5 | ~110 Go | Reste ~4 Go de marge |

Avec 12 threads, 5 vCPU ne posent aucun problème : un vCPU n'est réservé que lorsqu'il travaille.

Astuces pour tenir dans 16 Go aux phases suivantes :

- **On n'allume que ce dont l'exercice a besoin.** Le lab n'est pas une production : la DMZ peut être éteinte pendant un exercice AD.
- **Phase 2** : la version complète de GOAD (5 VM Windows) ne tient pas en 16 Go. On visera la variante allégée (GOAD-Light ou GOAD-Mini) avec Windows Server Core quand c'est possible.
- **Phase 3** : Wazuh tout-en-un demande environ 4 Go. On l'allumera avec 1 ou 2 cibles seulement.
- Dans VMware, laisser la RAM de chaque VM **sans réservation** pour que l'hôte reprenne la mémoire inutilisée.

## 9. Disques

- **NVMe 1 To** : les VM et leurs snapshots (dossier `D:\VMs\` ou équivalent). Les snapshots restent toujours à côté de leur VM.
- **HDD 2 To** : les ISO (`E:\ISO\`) et les **sauvegardes** (copie du dossier d'une VM éteinte, export de la configuration d'OPNsense). Un snapshot n'est pas une sauvegarde : si le NVMe meurt, les snapshots meurent avec lui.

## 10. Ce qui ne va jamais dans Git

- Le fichier `config.xml` d'OPNsense **brut** : il contient le hash du mot de passe root et les **clés privées WireGuard**. On publie seulement des captures ou une version nettoyée.
- Les fichiers `.conf` des clients WireGuard (ils contiennent la clé privée).
- Les mots de passe des VM.
