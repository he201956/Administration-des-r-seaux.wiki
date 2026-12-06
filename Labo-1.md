Participant :
* Victor Somers

## Mon Infrastructure :

<img width="751" height="545" alt="Capture d&#39;écran 2026-12-06 123317" src="https://github.com/user-attachments/assets/4b967c39-26eb-454c-aecd-c39ec54fb19e" />

### fwns2901

| Nom | IPv4 | Adresse MAC |
| :--- | :--- | :--- |
| stuMgm | 172.31.80.229/24 | bc:24:11:4a:3a:96 |
| stuWan | 172.31.90.29/24 | bc:24:11:b2:f3:81 |
| stuVmNet | / | bc:24:11:dd:c2:3b |
| vmnets.290 | 10.29.0.254/24 | / |

### hyps2901

| Nom | IPv4 | Adresse MAC |
| :--- | :--- | :--- |
| stuMgm (vmbr0) | 172.31.80.29/24 | bc:24:11:29:52:94 |
| stuMig (nic2) | / | bc:24:11:43:63:d4 |
| stuVmNet (vmnets) | / | bc:24:11:96:cd:40 |
| stuSan (nic3) | / | bc:24:11:4e:79:7d |

*(Note : l'interface `vmnets.290` en `10.29.0.253/24` n'a été configurée que temporairement lors de l'étape de validation puis supprimée afin de ne pas exposer l'hyperviseur sur le réseau des machines virtuelles.)*

### VM 100 (Labo1)

| Nom | IPv4 | Adresse MAC |
| :--- | :--- | :--- |
| net0 (vmnets, tag 290) | DHCP (10.29.0.50 - 10.29.0.100) | bc:24:11:0e:38:0f |

---

## Comment réaliser le premier laboratoire :

Avant de commencer la configuration, je dois d'abord accéder à mes machines virtuelles sur l'hyperviseur commun via Proxmox.

Il existe 2 façons d'y accéder :
1. Via une connexion Bureau à distance (RDP) depuis un ordinateur de l'EPHEC (ou VDI)
2. Via l'accès web à l'adresse https://hyp-01.lab.ephec-ti.be/

Je fais partie du groupe 29, mon adresse IP avec port pour accéder au serveur de rebond via RDP est donc : `193.190.65.82:33896` (ou `193.190.65.82:33895`).

### Mise en route :

La première étape vers une infrastructure solide consiste à mettre en place un pare-feu. Pour ce laboratoire, j'utilise **pfSense**, qui agira uniquement comme routeur pour le moment.

Une fois connecté à Proxmox (`hyp-01.lab.ephec-ti.be`) :
1. Sélectionner le nœud associé à mon groupe (`hyp-06`)
2. Choisir la machine virtuelle `fwns2901` (VM 4293) et relever les adresses MAC dans l'onglet *Matériel*
3. Démarrer la machine virtuelle et ouvrir l'onglet **Console** pour installer pfSense

Lors de l'installation, j'ai attribué la configuration suivante à l'interface WAN (reliée à `stuWan`) :
* Adresse IP : `172.31.90.29/24` (29 est mon numéro de groupe)
* Passerelle : `172.31.90.254`
* Serveur DNS : `172.31.90.254`

---

Après avoir configuré l'interface WAN, j'ai poursuivi les étapes jusqu'à la fin de l'installation de pfSense.

Une fois pfSense installé et démarré, j'assigne chaque interface à un réseau différent (`WAN`, `LAN`, `OPT1`) via l'option **1) Assign Interfaces** :
* `WAN` -> `vtnet0` (`stuWan`)
* `LAN` -> `vtnet1` (`stuMgm`)
* `OPT1` -> `vtnet2` (`stuVmNet`)

L'étape suivante consiste à attribuer les adresses IP en sélectionnant l'option **2) Set interface(s) IP address** dans la console :
* **Interface WAN :** `172.31.90.29/24` avec la passerelle par défaut `172.31.90.254` (`y` pour la définir comme passerelle par défaut).
* **Interface LAN (gestion) :** `172.31.80.229/24` sans passerelle.

Je réponds `n` à tous les autres choix (DHCP, IPv6, retour en HTTP) afin de n'activer aucun serveur DHCP pour l'instant.

Mon écran console ressemble maintenant à ceci :

<img width="815" height="348" alt="Capture d&#39;écran 2026-12-06 114110" src="https://github.com/user-attachments/assets/69f07c71-aa82-46e1-98ea-ba19429be55a" />


Maintenant que la configuration de base est effectuée, je peux accéder à l'interface graphique (GUI) du pare-feu pour le configurer.

Pour réaliser les étapes suivantes, il faut se connecter au serveur de rebond de l'EPHEC via une connexion Bureau à distance (RDP) :

<img width="953" height="449" alt="Capture d&#39;écran 2026-12-06 114313" src="https://github.com/user-attachments/assets/09a69812-11e9-425d-a991-a67807ada0ff" />


Une fois connecté au bureau virtuel, j'ouvre un navigateur web et j'entre l'adresse IP de gestion du pare-feu (`https://172.31.80.229`) pour accéder à l'interface pfSense.

**Configuration du réseau des VMs dans pfSense :**
Pour permettre à mes futures machines virtuelles d'accéder à Internet tout en isolant le trafic de mon groupe, je dois configurer une interface VLAN :
1. Aller dans **Interfaces / Assignments / VLANs** et créer un VLAN avec l'étiquette (VLAN Tag) **`290`** (29 = numéro de groupe) en choisissant **`OPT1` (`vtnet2`)** comme interface parente.
2. Retourner dans **Interfaces / Assignments**, ajouter la nouvelle interface créée (`OPT2`), cliquer dessus, cocher **Enable interface**, sélectionner **Static IPv4** et saisir l'adresse IPv4 statique **`10.29.0.254/24`**. Enregistrer et appliquer les changements.
3. Aller dans **Firewall / Rules**, sélectionner **`OPT2`** et créer une règle autorisant tout le trafic (**Pass**, protocole **`IPv4*`**, source `*`, destination `*`). Appliquer les changements.
4. Aller dans **Services / DHCP Server**, sélectionner **`OPT2`**, cocher **Enable DHCP server on OPT2 interface** et définir la plage d'adresses (**Address Pool Range**) de **`10.29.0.50`** à **`10.29.0.100`**. Enregistrer.

---

**Configuration de l'hyperviseur Proxmox (`hyps2901`) :**

Après avoir installé Proxmox VE sur la VM `hyps2901` (sur le disque de 8 Go, avec l'IP de gestion `172.31.80.29/24`, passerelle et DNS `172.31.80.254`), j'accède à son interface web sur `https://172.31.80.29:8006` depuis le serveur de rebond.

Tout d'abord, je configure le **Linux Bridge** pour le réseau des machines virtuelles. Dans **hyps2901 → Système → Réseau**, je crée un nouveau Linux Bridge nommé **`vmnets`** avec les paramètres suivants :
* Aucune adresse IP attribuée
* **Gère les VLAN (VLAN aware)** : coché
* **Ports du pont (Bridge ports)** : `nic1` (l'interface physique connectée au réseau `stuVmNet`)

La configuration n'étant pas appliquée immédiatement, il faut cliquer sur **Appliquer la configuration** en haut de la page.

<img width="953" height="383" alt="Capture d&#39;écran 2026-12-06 115930" src="https://github.com/user-attachments/assets/2884f5ab-b7b4-442e-9560-4343b0a13af0" />


Ensuite, je configure le stockage **ZFS** en allant dans **hyps2901 → Disques → ZFS** afin de créer un pool ZFS en **RAID 1 (Mirror)** avec les deux disques de 16 Go disponibles, ce qui assure un stockage redondant pour mes machines virtuelles.

<img width="950" height="349" alt="Capture d&#39;écran 2026-12-06 120246" src="https://github.com/user-attachments/assets/9a6f9ef8-2eef-442f-a2da-af082725c9a1" />


Enfin, je sélectionne le stockage **`local (hyps2901)` → Images ISO**, je clique sur **Télécharger depuis l'URL** et je colle le lien de l'image ISO *netinst* de Debian.

<img width="256" height="89" alt="Capture d&#39;écran 2026-12-06 123441" src="https://github.com/user-attachments/assets/8f4c0af6-8453-4f19-af0e-96033dbeaf1a" />


### Validation :

Pour vérifier que ma configuration réseau et VLAN fonctionne correctement, je crée temporairement une interface **Linux VLAN** nommée **`vmnets.290`** avec l'adresse IP **`10.29.0.253/24`** dans **hyps2901 → Système → Réseau**, puis j'applique la configuration :

<img width="954" height="372" alt="Capture d&#39;écran 2026-12-06 120555" src="https://github.com/user-attachments/assets/e33c769f-f65d-4b4b-a91d-c860bf5e8851" />


J'ouvre ensuite le **Shell** de `hyps2901` et je teste si je peux joindre la passerelle pfSense (`10.29.0.254`) via la commande `ping -c 4 10.29.0.254` :

<img width="954" height="320" alt="Capture d&#39;écran 2026-12-06 122756" src="https://github.com/user-attachments/assets/1a2a89dd-7a49-41a3-b6e0-31353bd29fd5" />


Le test étant concluant (`0% packet loss`), je supprime l'interface temporaire `vmnets.290` dans **Système → Réseau** et je clique sur **Appliquer la configuration** afin de ne laisser aucune adresse IP de ce sous-réseau exposée sur l'hyperviseur :

<img width="951" height="316" alt="Capture d&#39;écran 2026-12-06 122907" src="https://github.com/user-attachments/assets/996fa1fd-12e9-4306-ab90-ac78058a11a4" />


### Machine virtuelle :

Je peux maintenant déployer ma première machine virtuelle. Depuis l'interface Proxmox, je clique sur **Créer une VM** en haut à droite avec les paramètres suivants :
* **OS :** image ISO Debian téléchargée
* **Disques :** disque **VirtIO Block** de **8 Go** sur le stockage `ZFS`
* **Réseau :** pont **`vmnets`**, **Tag VLAN `290`**, et **Pare-feu** désactivé

<img width="944" height="287" alt="Capture d&#39;écran 2026-12-06 122957" src="https://github.com/user-attachments/assets/8b27af95-c4a9-4a28-b846-70987c4878fb" />


Je démarre ensuite la machine virtuelle, j'installe Debian 13, puis je vérifie dans sa **Console** qu'elle a bien reçu une adresse IP via DHCP et qu'elle accède à Internet avec `ping www.google.com` :

<img width="956" height="307" alt="Capture d&#39;écran 2026-12-06 123117" src="https://github.com/user-attachments/assets/99048702-a66c-4531-bbd5-4ec0e4f687d2" />
