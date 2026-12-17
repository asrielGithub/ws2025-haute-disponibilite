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
