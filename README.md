# ws2025-haute-disponibilite
Laboratoire d'administration Windows Server 2025 et haute disponibilité (NLB, Failover Clustering et Hyper-V) sur VMware Workstation Pro, conçu étape par étape avec plan d'adressage, automatisation PowerShell et documentation évolutive.

# Haute Disponibilité sous Windows Server 2025 (MSSB-07)

Laboratoire pratique d'ingénierie systèmes et haute disponibilité réalisé sous **Windows Server 2025** dans **VMware Workstation Pro**, à partir du support de cours *Haute Disponibilité – Administration Windows Server* (`MSSB-07`) et de la série de TP associée.

## Objectifs du projet
- Déployer et administrer des machines virtuelles **Windows Server 2025** (`SRV`, `CORP1`, `CORP2`) dans un environnement virtualisé optimisé.
- Mettre en place un plan d'adressage IP structuré et des services réseau/système associés.
- Explorer et implémenter les mécanismes de haute disponibilité :
  - **Network Load Balancing (NLB)** : répartition de charge, adresse IP virtuelle (VIP), modes de fonctionnement, filtrage et affinité.
  - **Failover Clustering** : basculement automatique, stockage partagé / CSV, quorum, quorum dynamique et Cluster-Aware Updating (CAU).
  - **Hyper-V** : commutateurs virtuels, disques virtuels, gestion des VM et haute disponibilité de virtualisation.
- Combiner administration graphique (GUI) et automatisation **PowerShell**, puis enrichir progressivement le laboratoire avec de nouveaux composants et cas pratiques.

## Environnement & organisation
- **Hyperviseur hôte :** VMware Workstation Pro (avec gestion rigoureuse des ressources RAM et stockage).
- **Système invité :** Windows Server 2025.
- **Approche :** progression incrémentale étape par étape, validation à chaque phase, traçabilité des configurations et documentation technique.

---

## Fiche de rappels — Configuration VMware, Réseau, TP & GitHub

### 1. Poste hôte & contraintes de laboratoire
- **OS hôte :** Windows 11
- **Matériel de référence :** Intel Core i7, Intel Iris Xe, **16 Go de RAM**, **1 To de stockage** (~200 Go libres à la référence)
- **Règles d'optimisation :**
  - Privilégier les disques virtuels dynamiques (allocation à la demande) plutôt que la pré-allocation complète.
  - Ne pas faire tourner trop de VM en parallèle afin de garder de la RAM disponible pour Windows 11 et éviter le swap disque.
  - Si la virtualisation imbriquée (`Intel VT-x/EPT`) n'est pas exposée à l'invité (hyperviseur actif sur l'hôte), continuer sans VT-x imbriqué pour les VM standards (`SRV`, `CORP1`, `CORP2`).

### 2. Paramètres type d'une VM sous VMware Workstation Pro
- **Système d'exploitation invité :** Windows Server 2025 (ex. *Windows Server 2025 Datacenter / Centre de données*)
- **Nom de machine cible :** `SRV`, puis `CORP1` et `CORP2`
- **Mémoire vive (RAM) :** `4096 Mo` (4 Go) par VM en phase de travail (à adapter selon le nombre de VM lancées simultanément)
- **Processeurs :** `1` processeur, `2` cœurs par processeur (soit `2` vCPU)
- **Disque virtuel :** disque dynamique (ex. `60 Go` max), en fichier unique ou fractionné selon le besoin

### 3. Plan d'adressage IP (`192.168.10.0/24`)
- **Masque de sous-réseau :** `255.255.255.0` (`/24`)
- **Passerelle par défaut :** `192.168.10.2`
- **DNS préféré :** `192.168.10.10`
- **DNS auxiliaire :** `8.8.8.8`

| Machine / VIP | Rôle prévu | Adresse IPv4 | Masque | Passerelle | DNS préféré | DNS auxiliaire |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SRV** | Serveur principal / services de base | `192.168.10.10` | `255.255.255.0` | `192.168.10.2` | `192.168.10.10` | `8.8.8.8` |
| **CORP1** | Nœud 1 | `192.168.10.11` | `255.255.255.0` | `192.168.10.2` | `192.168.10.10` | `8.8.8.8` |
| **CORP2** | Nœud 2 | `192.168.10.12` | `255.255.255.0` | `192.168.10.2` | `192.168.10.10` | `8.8.8.8` |
| **VIP Cluster NLB** | Adresse virtuelle partagée (ex. `monsite.mssup.lab`) | `192.168.10.100` | `255.255.255.0` | — | — | — |
| **VIP Failover Cluster** | Adresse IP d'administration du cluster | `192.168.10.200` | `255.255.255.0` | — | — | — |

### 4. Comptes utilisateurs & mots de passe
- **Utilisateur personnel demandé :** `Gama` sur chacune des machines (`SRV`, `CORP1`, `CORP2`).
- **Politique de complexité Windows Server :** par défaut, Windows Server exige un mot de passe complexe (majuscule, minuscule, chiffre, longueur minimale). Prévoir un mot de passe conforme à la stratégie locale/domaine (ex. `Azerty123` plutôt que `azerty123` en minuscules uniquement).

### 5. Synthèse des notions du TP (`MSSB-07`)
- **Network Load Balancing (NLB — TP 10.1) :**
  - Répartit le trafic entrant sur plusieurs nœuds (ex. IIS / SharePoint) via une IP virtuelle commune et un nom DNS.
  - Modes de fonctionnement : **Unicast**, **Multicast**, **IGMP multicast**.
  - Modes de filtrage : **Hôte multiple**, **Hôte unique**, **Aucun**.
  - Modes d'affinité (en *Hôte multiple*) : **Aucune**, **Unique**, **Réseau**.
  - Bonne pratique : n'ouvrir que les ports strictement nécessaires (`80`, `443`, etc.).
- **Failover Clustering (TP 10.2) :**
  - Basculement automatique des rôles/services critiques en cas de panne d'un nœud ou de perte de *heartbeat* sur stockage partagé / iSCSI.
  - **CSV (Cluster Shared Volume) :** accès simultané en lecture/écriture sur un volume partagé par plusieurs nœuds.
  - **Quorum, Quorum dynamique & Témoin dynamique :** vote (nœuds, disque témoin, partage témoin), ajustement dynamique des votes (*last-man standing* depuis WS 2012) et gestion du vote du témoin (depuis WS 2012 R2).
  - **Cluster-Aware Updating (CAU) :** mises à jour orchestrées avec basculement des rôles avant redémarrage.
- **Hyper-V (TP 10.3) :**
  - Prérequis : CPU 64 bits (`Intel VT` / `AMD-V`), `DEP`, `Intel XD` / `AMD NXM` ; installation du rôle + commutateurs virtuels (*Externe*, *Interne*, *Privé*) + redémarrages.
  - Stockage VM (`VHD` / `VHDX`), cartes réseau virtuelles, gestion des *Snapshots* (impact perf / fusion), module PowerShell `Hyper-V` (`*-VM`), et haute disponibilité (CSV, *Live Migration*, *Storage Migration*, *Réplication*).

### 6. Dépôt GitHub (`ws2025-haute-disponibilite`)
- **À déposer :** les schémas d'architecture, notes techniques, scripts/configs légers et documentation.
- **À exclure (`.gitignore`) :** les gros fichiers de disques virtuels et fichiers temporaires/instantanés (`*.vmdk`, `*.vmem`, `*.vmsd`, `*.vmss`, `*.nvram`, `*.vhdx`, `*.vhd`, `*.iso`), ainsi que tout mot de passe, clé ou donnée sensible.
