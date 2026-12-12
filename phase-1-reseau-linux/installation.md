# Phase 1 · Installation pas à pas

L'ordre compte : chaque étape s'appuie sur la précédente, et chaque étape se termine par un **test** et un **snapshot**. Si une étape casse tout, on revient au snapshot précédent au lieu de chercher pendant des heures.

Architecture de référence : [architecture.md](architecture.md) · Règles : [regles-pare-feu.md](regles-pare-feu.md)

---

## Étape 0 · Préparer le PC

1. **Virtualisation activée dans le BIOS** : sur Ryzen, l'option s'appelle *SVM Mode*. Vérifier dans le Gestionnaire des tâches > Performances > Processeur : « Virtualisation : Activé ».
2. **Installer VMware Workstation Pro** (gratuit pour un usage personnel, téléchargement depuis le portail Broadcom, compte gratuit nécessaire).
3. **Créer les dossiers** :
   - NVMe : `D:\VMs\` (une VM = un sous-dossier)
   - HDD : `E:\ISO\` et `E:\Backups\`
4. **Télécharger les ISO** dans `E:\ISO\` et **vérifier leur empreinte SHA256** (`Get-FileHash fichier.iso` dans PowerShell, à comparer avec celle publiée sur le site officiel). C'est le premier réflexe sécurité : vérifier qu'on installe bien ce que l'éditeur a publié.
   - OPNsense : image **dvd**, amd64 (opnsense.org)
   - Debian 13 : image **netinst** amd64 (debian.org)
   - Kali : l'image **VMware** prête à l'emploi (kali.org), plus rapide qu'une installation

✅ Test : VMware démarre. 📸 Rien à sauvegarder encore.

## Étape 1 · Créer les réseaux virtuels

`Edit > Virtual Network Editor` (bouton *Change Settings* pour avoir les droits administrateur).

| VMnet | Type | DHCP VMware | Carte de l'hôte | Sous-réseau à saisir |
| --- | --- | --- | --- | --- |
| VMnet8 | NAT | laisser actif | oui (par défaut) | ne pas toucher, **noter** le sous-réseau |
| VMnet10 (LAN) | Host-only | ❌ décoché | ❌ décochée | `10.10.10.0` / `255.255.255.0` |
| VMnet11 (SERVEURS) | Host-only | ❌ | ❌ | `10.10.20.0` |
| VMnet12 (DMZ) | Host-only | ❌ | ❌ | `10.10.30.0` |
| VMnet13 (ATTAQUE) | Host-only | ❌ | ❌ | `10.10.66.0` |
| VMnet19 (MGMT) | Host-only | ❌ | ✅ **cochée** (temporaire) | `10.10.99.0` |

Puis dans Windows : `Paramètres réseau > Modifier les options d'adaptateur > VMware Network Adapter VMnet19 > IPv4` : IP `10.10.99.10`, masque `255.255.255.0`, **pas de passerelle** (sinon Windows essaierait d'envoyer son trafic Internet dans le lab).

✅ Test : `ipconfig` affiche bien `10.10.99.10` sur VMnet19.

## Étape 2 · Créer la VM OPNsense

`File > New Virtual Machine > Custom` :
- Système invité : *Other > FreeBSD 14 64-bit*
- 2 vCPU, 2 Go de RAM, disque 32 Go (un seul fichier), sur le NVMe
- ISO : l'image dvd d'OPNsense

Avant de démarrer, `Edit virtual machine settings` : **ajouter des cartes réseau** pour en avoir six, dans cet ordre :

| Carte VMware | VMnet | Deviendra dans OPNsense |
| --- | --- | --- |
| Network Adapter 1 | VMnet8 | WAN |
| Network Adapter 2 | VMnet19 | LAN, renommée **MGMT** |
| Network Adapter 3 | VMnet10 | OPT1 → **LAN** (postes) |
| Network Adapter 4 | VMnet11 | OPT2 → **SERVEURS** |
| Network Adapter 5 | VMnet12 | OPT3 → **DMZ** |
| Network Adapter 6 | VMnet13 | OPT4 → **ATTAQUE** |

Pourquoi MGMT prend la place de « LAN » ? OPNsense ajoute automatiquement sur son interface LAN une règle *anti-lockout* et une règle « tout autoriser ». Ces deux règles ont leur place sur le réseau d'administration, pas sur le réseau des postes.

Astuce : noter l'**adresse MAC** de chaque carte (bouton *Advanced*). Au moment d'assigner les interfaces, OPNsense affiche les MAC, c'est le moyen sûr de ne pas se tromper.

## Étape 3 · Installer OPNsense

1. Démarrer la VM. Se connecter avec l'utilisateur `installer` (mot de passe indiqué dans la documentation officielle).
2. Installer sur le disque (ZFS ou UFS, les deux conviennent ; UFS est plus léger en RAM). **Choisir un vrai mot de passe root** et le garder dans un gestionnaire de mots de passe, jamais dans le dépôt.
3. Retirer l'ISO, redémarrer.
4. Dans le menu console :
   - option **1 · Assign interfaces** : WAN = la carte de VMnet8, LAN = la carte de VMnet19, puis les quatre autres en OPT (en s'aidant des MAC) ;
   - option **2 · Set interface IP address** : LAN = `10.10.99.1/24`, sans DHCP. WAN : IP fixe dans le réseau VMnet8 (ex. `192.168.x.10/24`, passerelle `192.168.x.2`, la passerelle NAT de VMware).

✅ Test : depuis Windows, `ping 10.10.99.1` répond, puis ouvrir `https://10.10.99.1` dans le navigateur.

📸 Snapshot `01-opnsense-installe`.

## Étape 4 · Configurer OPNsense

Dans l'interface web :

1. **Assistant de démarrage** : nom d'hôte `fw`, domaine `lab.local`, DNS Unbound activé, fuseau horaire Europe/Paris.
2. **Interfaces** : renommer et activer chaque interface (`Interfaces > [OPTx]`) avec son IP `.1` (voir le plan d'adressage). Sur WAN, **décocher *Block private networks*** (explication dans les règles).
3. **DHCP** (`Services > Dnsmasq DNS & DHCP` ou `Kea DHCP` selon la version) : plages `.100–.199` sur LAN et ATTAQUE uniquement.
4. **Alias** puis **règles**, interface par interface, exactement comme dans [regles-pare-feu.md](regles-pare-feu.md). Activer la journalisation sur les règles *Block*.
5. **Sauvegarder la configuration** : `System > Configuration > Backups > Download` vers `E:\Backups\`. Ce fichier contient des secrets : **il ne va pas dans Git**.

✅ Test : `Firewall > Rules` montre les règles sur chaque interface, sans erreur.

📸 Snapshot `02-opnsense-regles`.

## Étape 5 · Le serveur Debian dans la DMZ

1. Nouvelle VM : *Debian 12.x 64-bit* (le profil Debian 12 convient pour Debian 13), 1 vCPU, 1 Go, 20 Go, carte réseau sur **VMnet12**.
2. Installation netinst : pas d'environnement de bureau, cocher seulement **serveur SSH** et utilitaires usuels. Ne pas définir de mot de passe root (l'utilisateur créé aura `sudo`).
3. IP fixe : `10.10.30.10/24`, passerelle `10.10.30.1`, DNS `10.10.30.1`.
4. `sudo apt install nginx`.

✅ Test : `ping 10.10.30.1` répond, `apt update` fonctionne, `curl -I http://example.com:8080` échoue (bloqué par la règle 4 de la DMZ).

📸 Snapshot `03-debian-avant-durcissement`. On garde cet état « avant » pour le write-up de durcissement.

## Étape 6 · Kali dans la zone ATTAQUE

1. Décompresser l'image VMware de Kali dans `D:\VMs\kali\`, l'ouvrir dans VMware.
2. Réglages : 2 vCPU, 3 Go, carte réseau sur **VMnet13**.
3. Démarrer, changer le mot de passe par défaut tout de suite (`passwd`).

✅ Test : dérouler le tableau « Vérifier que les règles marchent » de [regles-pare-feu.md](regles-pare-feu.md#vérifier-que-les-règles-marchent). Chaque blocage doit apparaître dans `Firewall > Log Files > Live View`. Faire des captures : ce sont les preuves du livrable.

📸 Snapshot `04-kali-pret`.

## Étape 7 · WireGuard

1. Côté OPNsense, `VPN > WireGuard` :
   - **Instance** : nom `wg-admin`, générer la paire de clés, port `51820`, adresse du tunnel `10.10.200.1/24`.
   - **Peer** pour ton PC : l'outil *Peer generator* d'OPNsense crée la paire de clés du client, lui attribue `10.10.200.2/32` et produit la configuration à importer. Endpoint : l'IP WAN d'OPNsense. AllowedIPs côté client : `10.10.0.0/16`.
   - Cocher *Enable WireGuard*, appliquer.
2. `Interfaces > Assignments` : assigner l'interface `wg0`, la nommer **WG**, l'activer (sans IP à saisir, elle vient de l'instance).
3. Règles : WAN règle 1 (UDP 51820) et les règles de l'interface WG.
4. Sur Windows : installer le client WireGuard officiel, importer la configuration, activer le tunnel. **Le fichier `.conf` contient la clé privée du client : ne jamais le committer.**

✅ Test : tunnel actif, `https://10.10.200.1` ouvre OPNsense, `ssh` vers `10.10.30.10` fonctionne. Dans OPNsense, `VPN > WireGuard > Status` affiche un *handshake* récent.

5. **Couper le raccourci** : dans le Virtual Network Editor, décocher la carte de l'hôte sur VMnet19. Désormais, ton PC n'entre dans le lab **que** par le tunnel.

✅ Test : tunnel coupé, `10.10.99.1` et `10.10.30.10` sont injoignables. Tunnel actif, tout revient.

📸 Snapshot `05-wireguard` sur OPNsense, et nouvel export de la configuration vers `E:\Backups\`.

## Étape 8 (facultative) · Accès depuis l'extérieur

À faire seulement une fois tout le reste maîtrisé, parce que cela ouvre un port sur Internet.

1. VMware : Virtual Network Editor > VMnet8 > *NAT Settings* > *Add* : UDP, port hôte `51820` → IP WAN d'OPNsense, port `51820`.
2. Box : redirection UDP `51820` → IP de ton PC sur le réseau de la maison.
3. Autoriser le flux dans le pare-feu Windows si nécessaire.
4. Créer un peer séparé (`10.10.200.3`) pour le portable : un appareil = une clé, pour pouvoir en révoquer un sans toucher aux autres.

Risque à connaître : le port 51820 est visible d'Internet, mais WireGuard ne répond à aucun paquet non signé par une clé connue. C'est le service le moins risqué qu'on puisse exposer, et le seul exposé.

## Étape 9 · Documenter

- Mettre à jour le schéma si quelque chose a changé.
- Captures des règles et des blocages dans les journaux (sans IP publique ni clé visible).
- Cocher les livrables dans le [README de la phase](README.md).
