# Documentation

Ce laboratoire a pour objectif de configurer un cluster en utilisant deux hyperviseurs Proxmox et un réseau de stockage partagé (SAN) pour le stockage partagé des machines virtuelles (VM). Les principaux objectifs sont d'améliorer l'équilibrage de charge, la haute disponibilité, l'évolutivité et la gestion centralisée des ressources virtualisées.

## Objectifs

- Configurer un cluster Proxmox à deux nœuds.
- Configurer un SAN avec stockage iSCSI pour un accès partagé entre les nœuds.
- Valider la migration des VMs entre les nœuds pour garantir la haute disponibilité et la distribution des charges.

## 1. Introduction au Clustering et au SAN

### 1.1 Clustering

Un cluster est composé de plusieurs hyperviseurs fonctionnant comme une entité unique, offrant plusieurs avantages :

- **Équilibrage de charge** : Répartit les VMs entre les nœuds pour optimiser les ressources.
- **Haute disponibilité** : Permet la migration automatique des VMs en cas de défaillance d'un hyperviseur.
- **Évolutivité** : Ajout ou suppression facile d'hyperviseurs.
- **Gestion centralisée** : Un cluster fonctionne généralement sous un système de gestion centralisé.

### 1.2 Réseau de Stockage (SAN)

Le SAN offre un stockage basé sur le réseau accessible à bas niveau, simulant un stockage directement attaché. Il est particulièrement utile dans les environnements de cluster en garantissant un accès partagé et résilient aux ressources de stockage virtualisées.

#### Protocoles principaux de SAN :
- **Fibre Channel** : Réseau haute vitesse, faible latence et sans pertes.
- **iSCSI** : Utilise TCP/IP standard pour un déploiement plus simple dans les petits réseaux.

**Références :**
- [Storage area network - Wikipedia](https://en.wikipedia.org/wiki/Storage_area_network)
- [iSCSI - Wikipedia](https://en.wikipedia.org/wiki/ISCSI)

---

## Table d'adressage (HYP-stu-321)

| Numéro d'interface | Interface Linux (Nom) | Adresse MAC       | Bridge associé | Type     |
|---------------------|-----------------------|-------------------|----------------|----------|
| 1                   | enp6s18              | BC:24:11:78:CA:DA | mgmt           | Manuel   |
| 2                   | enp6s19              | BC:24:11:F2:87:62 | mig            | Manuel   |
| 3                   | enp6s20              | BC:24:11:6A:18:D1 | san            | Manuel   |
| 4                   | enp6s21              | BC:24:11:D2:68:C0 | lan            | Manuel   |
| 5                   | vmbr0                | N/A               | N/A            | Statique |
| 6                   | lan                  | N/A               | N/A            | Manuel   |
| 7                   | migration            | N/A               | N/A            | Statique |
| 8                   | san                  | N/A               | N/A            | Statique |

---

## 2. Pré-requis

Assurez-vous de disposer de :
1. Deux VMs Debian préparées lors du laboratoire précédent.
2. Deux hyperviseurs Proxmox, dont un nouvellement installé pour ce cluster.

### 2.1 Configuration des dépôts pour Proxmox

Par défaut, Proxmox utilise des dépôts payants. Pour configurer des dépôts gratuits :

1. Supprimez les fichiers dans `/etc/apt/sources.list.d/*`.
2. Remplacez le contenu de `/etc/apt/sources.list` par :

```txt
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
deb http://security.debian.org/debian-security bookworm-security main contrib
```

---

## 3. Préparation Réseau

Configurez des ponts réseau (bridges) pour chaque hyperviseur.

### 1. Bridge SAN
- IP : 10.250.3.32 et 10.250.3.33
- Interface : Liée au réseau SAN
- MTU : Réglez sur 9000

### 2. Bridge Migration
- IP : 10.250.3.32 et 10.250.3.33
- Interface : Connectée au réseau de migration

### 3. Bridge LAN
- Pas d'IP nécessaire
- Activez les VLANs
- Interface : Connectée au réseau LAN

---

## 4. Création du Cluster

### 1. Créer un cluster sur le premier hyperviseur
- Naviguez vers _Datacenter > Cluster > Create Cluster_.
- Utilisez le bridge de migration pour le réseau de cluster.

### 2. Joindre le cluster depuis le second hyperviseur
Utilisez les informations obtenues dans _Datacenter > Cluster > Join Information_ du premier hyperviseur.

---

## 5. Configuration du SAN

### 5.1 Configuration iSCSI
1. Ajoutez iSCSI dans _Datacenter > Storage > Add > iSCSI_.
2. Paramétrez :
   - **IP du portail** : 10.250.32.1
   - **Nœuds** : Tous

---

## 6. Validation

1. **Test Ping** : Vérifiez la connectivité réseau entre les VMs.
2. **Migration de VM** : Migrez une VM vers le nouveau stockage LVM. Confirmez la connectivité après migration par un autre test de ping.