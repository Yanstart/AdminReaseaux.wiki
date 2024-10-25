
# TP d'Administration des Réseaux - Installation de Proxmox et Configuration de Machines Virtuelles

## Groupe : 32
### Contributeurs :
- **Nicolas Biermez (Karitchi)**
- **YANDO FOTSO Noël Junior (Yanstart)**

## Introduction
Ce TP a pour objectif de vous initier à l'utilisation de l'hyperviseur **Proxmox Virtual Environment (PVE)**, un outil permettant de créer des **machines virtuelles** (ou "VMs"). Une machine virtuelle est un logiciel qui simule le fonctionnement d'un ordinateur, permettant de créer plusieurs systèmes d'exploitation indépendants sur une seule machine physique.

La **virtualisation** consiste à exécuter plusieurs systèmes d'exploitation (comme Windows ou Linux) sur un même ordinateur, ce qui permet d'utiliser les ressources de manière plus efficace. **Proxmox** est un type d'outil appelé **hyperviseur**, qui permet de gérer ces machines virtuelles. Un **hyperviseur "bare metal"** fonctionne directement sur le matériel de l'ordinateur, offrant des performances optimisées par rapport à une solution qui tournerait dans un système d'exploitation.

Vous allez apprendre à configurer une infrastructure réseau composée de Proxmox installé sur une machine virtuelle, ainsi que trois autres VMs Debian (une version de Linux très utilisée). Le but est d'interconnecter ces machines pour permettre la communication réseau et l'accès à Internet, avec l'une des VMs jouant le rôle de **routeur** (un dispositif qui dirige le trafic réseau, comme une boîte qui gère la connexion Internet chez vous).

---

## 1. Installation de Proxmox dans une machine virtuelle

### Préparation
Pour commencer, assurez-vous d'être connecté au réseau de l'EPHEC afin d'accéder à la machine virtuelle **HYP-STU-321**, qui servira de base pour l'installation de Proxmox.

#### Qu'est-ce que Proxmox ?
**Proxmox** est un logiciel open source utilisé pour la **virtualisation** et la **gestion de conteneurs**. Il permet de créer et gérer facilement des machines virtuelles. C'est un choix populaire pour les **centres de données** (lieux où sont stockés les serveurs d'entreprises) et les **serveurs domestiques**. L'utilisation d'une machine virtuelle pour installer Proxmox est une bonne manière d'apprendre comment les centres de données modernes fonctionnent.

#### Étape 1 : Connexion à l'hyperviseur distant
- **Adresse** : `hyp-03.lssystem.be`
- **Identifiants** :
  - **Nom d'utilisateur** : `stu32`
  - **Mot de passe** : `Test1234`
- **Important** : Changez immédiatement le mot de passe après la première connexion :
  ```bash
  passwd
  ```
  > Pourquoi changer le mot de passe ? Il est crucial de sécuriser l'accès aux systèmes. Les mots de passe par défaut sont souvent connus et doivent être changés pour éviter les intrusions.

#### Étape 2 : Démarrer la machine virtuelle HYP-STU-321
- Sélectionnez **HYP-STU-321** dans l'interface de gestion.
- Cliquez sur **Allumer** pour démarrer la machine.
  > Démarrer une machine virtuelle revient à allumer un ordinateur. La différence est qu'ici, la machine n'est qu'un logiciel qui simule le matériel d'un vrai ordinateur.

#### Étape 3 : Installation de Proxmox
Suivez les instructions de l'installateur graphique :
- **Pays** : Belgique
- **Fuseau horaire** : CET (Central European Time)
- **Clavier** : Français (Belgique)
- **Mot de passe** : Choisissez un mot de passe sécurisé
- **Adresse e-mail** : Fournissez une adresse e-mail valide pour recevoir les notifications système.
- **Disque** : Sélectionnez le disque de 8 Go pour l'installation.
- **Adresse IP** : `172.16.0.32/24` (Une adresse IP permet d'identifier un appareil sur un réseau)
- **Passerelle** : `172.16.0.1` (Le routeur qui connecte le réseau à Internet)
- **DNS** : `1.1.1.1` (Cloudflare, un fournisseur de services DNS qui transforme les adresses web en adresses IP)
- **Nom de domaine complet (FQDN)** : `hyp-stu-32.ephec.lab`
- **Interface réseau** : Sélectionnez l'interface disponible pour le réseau principal.

L'installation de Proxmox peut prendre plusieurs minutes. Une fois terminée, accédez à l'interface web via **https://172.16.0.32:8006** et acceptez le certificat auto-signé.
> Le certificat auto-signé est un moyen de sécuriser les connexions web. Il n'est pas "officiellement" reconnu, mais il chiffre la connexion.

### Erreurs potentielles
- **Problèmes de disque** : Si le disque sélectionné ne fonctionne pas, il peut nécessiter un reformatage.
- **Problèmes de réseau** : Assurez-vous que l'adresse IP, la passerelle et le DNS sont correctement configurés. Le réseau est essentiel pour la communication entre les machines.

---

## 2. Configuration de l'hyperviseur

### Qu'est-ce qu'un hyperviseur ?
Un **hyperviseur** est un logiciel qui permet d'exécuter plusieurs machines virtuelles sur un même ordinateur physique. Il est couramment utilisé dans les **centres de données** pour gérer les ressources et assurer la flexibilité dans l'allocation des serveurs.

### Configuration initiale
L'objectif est maintenant de configurer l'hyperviseur pour gérer les machines virtuelles et le réseau.

#### Étape 1 : Connexion à la machine "jump"
Utilisez **Remote Desktop Connection** pour accéder à la machine "jump" : `193.190.65.82:33893`.
> Une machine "jump" est un point d'entrée sécurisé permettant d'accéder à d'autres systèmes sur un réseau privé. Elle sert de passerelle.

#### Étape 2 : Accéder à l'interface web de Proxmox
- Ouvrez un navigateur sur "jump" et accédez à **https://172.16.0.32:8006**.
- Acceptez le certificat auto-signé.

#### Étape 3 : Création des bridges réseau
- Naviguez vers **Datacenter > hyp-stu-32 > Network**.
- Vous verrez le bridge existant `vmbr0` (accès Internet).
- Créez deux nouveaux bridges :
  - **vmbr1** : utilisez les paramètres par défaut.
  - **vmbr2** : utilisez également les paramètres par défaut.
> Un **bridge** est un composant réseau qui agit comme un commutateur virtuel pour connecter plusieurs machines sur le même réseau.

#### Étape 4 : Création d'un volume ZFS en RAID 1
- Allez dans **Datacenter > hyp-stu-32 > Disks**.
- Créez un volume ZFS en **RAID 1** avec les deux disques disponibles (nommé **VMs**).
> Le **RAID 1** est une configuration qui duplique les données sur deux disques pour plus de sécurité. En cas de panne d'un disque, les données restent accessibles sur l'autre.

#### Étape 5 : Télécharger l'ISO de Debian 12
- Dans **Datacenter > hyp-stu-32 > local > ISO**, cliquez sur **Download from URL** et entrez l'URL de l'image ISO de **Debian 12**.
> Un fichier **ISO** est une copie d'un disque de démarrage, souvent utilisé pour installer des systèmes d'exploitation comme **Debian**, une version populaire de Linux.

---

## 3. Création de machines virtuelles dans l'hyperviseur

### Qu'est-ce qu'une machine virtuelle ?
Une **machine virtuelle** est un logiciel qui imite un ordinateur complet, permettant d'exécuter des systèmes d'exploitation comme Linux ou Windows dans un environnement isolé. Chaque VM peut avoir son propre système d'exploitation et ses applications.

### Objectif
Vous allez créer trois VMs : **debian-01**, **debian-02**, et **debian-03**.

#### Étape 1 : Création de debian-01
- Cliquez sur **Create VM** et configurez les paramètres suivants :
  - **Node** : hyp-stu-32
  - **VM ID** : 101
  - **Name** : debian-01
  - **OS** : ISO Debian 12
  - **Hard Disk** : 4 Go (Storage : VMs)
  - **CPU** : 4 cœurs
  - **Memory** : 2000 Mo
  - **Network** : vmbr0

#### Étape 2 : Création de debian-02
- Répétez les étapes pour **debian-01**, mais avec **Network** configuré sur **vmbr1**.

#### Étape 3 : Création de debian-03 (Routeur)
- Ajoutez trois interfaces réseau, connectées à **vmbr0**, **vmbr1**, et **vmbr2**.
> Un routeur est un dispositif qui gère le trafic entre plusieurs réseaux.

---

## 4. Configuration de Debian 12

### Objectif
Installer Debian et configurer le réseau pour que les VMs puissent communiquer.

#### Étape 1 : Installation de Debian
- Démarrez chaque VM et suivez l'assistant d'installation :
  - **Partitionnement** : "Guided - use entire disk"
  - **Logiciels** : Installez uniquement les utilitaires standard

#### Étape 2 : Configurer les adresses IP
Chaque VM doit avoir une adresse IP spécifique pour pouvoir communiquer sur le réseau.

- **debian-01** :
  ```bash
  sudo nano /etc/network/interfaces
  ```
  ```
  auto ens19
  iface ens19 inet static
    address 172.16.0.132
    netmask 255.255.255.0
    gateway 172.16.0.1
  ```

- **debian-02** :
  ```bash
  sudo nano /etc/network/interfaces
  ```
  ```
  auto ens20
  iface ens20 inet static
    address 172.16.1.132
    netmask 255.255.255.0
    gateway 172.16.1.1
  ```

- **debian-03** (Routeur) :
  ```bash
  sudo nano /etc/network/interfaces
  ```
  ```
  auto ens19
  iface ens19 inet static
    address 172.16.0.1
    netmask 255.255.255.0

  auto ens20
  iface ens20 inet static
    address 172.16.1.1
    netmask 255.255.255.0

  auto ens21
  iface ens21 inet static
    address 172.16.2.1
    netmask 255.255.255.0
  ```

#### Étape 3 : Activer le routage sur debian-03
- Décommentez la ligne suivante dans **/etc/sysctl.conf** :
  ```
  net.ipv4.ip_forward=1
  ```
- Appliquez les modifications :
  ```bash
  sudo sysctl -p
  ```
  > Le routage permet aux VMs de communiquer entre différents sous-réseaux, ce qui est essentiel pour le partage des ressources.

- **Configurer les routes sur les autres VMs** :
  - **debian-01** :
    ```bash
    sudo ip route add 172.16.1.0/24 via 172.16.0.1
    ```
  - **debian-02** :
    ```bash
    sudo ip route add 172.16.0.0/24 via 172.16.1.1
    ```

---

## Conclusion
Ce TP vous a permis de créer un environnement de virtualisation avec **Proxmox**, de configurer plusieurs machines **Debian**, et de mettre en place un réseau avec routage. Vous avez découvert les concepts de la virtualisation, de la configuration réseau sous **Linux**, et du routage, essentiels dans le domaine des technologies de l'information.

---

## Bibliographie
- [Documentation officielle Proxmox](https://www.proxmox.com)
- [Debian Network Configuration](https://www.debian.org/doc/manuals/debian-reference/ch05.en.html)
- [Hyperviseur bare metal sur Wikipédia](https://en.wikipedia.org/wiki/Hypervisor)

---
