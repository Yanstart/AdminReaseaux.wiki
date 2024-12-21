# documentation

## Groupe : 32

### Contributeurs

- **Nicolas Biermez (Karitchi)**
- **YANDO FOTSO Noël Junior (Yanstart)**

## Introduction

Ce TP a pour objectif de vous initier à l'utilisation de l'hyperviseur **Proxmox Virtual Environment (PVE)**, un outil permettant de créer des **machines virtuelles** (ou "VMs"). Une machine virtuelle est un logiciel qui simule le fonctionnement d'un ordinateur, permettant de créer plusieurs systèmes d'exploitation indépendants sur une seule machine physique.

La **virtualisation** consiste à exécuter plusieurs systèmes d'exploitation (comme Windows ou Linux) sur un même ordinateur, ce qui permet d'utiliser les ressources de manière plus efficace. **Proxmox** est un type d'outil appelé **hyperviseur**, qui permet de gérer ces machines virtuelles. Un **hyperviseur "bare metal"** fonctionne directement sur le matériel de l'ordinateur, offrant des performances optimisées par rapport à une solution qui tournerait dans un système d'exploitation.

Vous allez apprendre à configurer une infrastructure réseau composée de Proxmox installé sur une machine virtuelle, ainsi que trois autres VMs Debian (une version de Linux très utilisée). Le but est d'interconnecter ces machines pour permettre la communication réseau et l'accès à Internet, avec l'une des VMs jouant le rôle de **routeur** (un dispositif qui dirige le trafic réseau, comme une boîte qui gère la connexion Internet chez vous).

## 1. [Installation de Proxmox dans une Machine Virtuelle](proxmox-installation)

## 2. [Configuration de Proxmox ](proxmox-configuration)

## 3. [Création de machines virtuelles](virtual-machines-creation)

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
    ![admin-des-réseaux-18 ](https://github.com/user-attachments/assets/d7fee6f9-8c76-4b5d-9c61-11664a2a4134)
    ![admin-des-réseaux-19 ](https://github.com/user-attachments/assets/04152c8a-dea6-455d-921a-f4725e794344)
    ![admin-des-réseaux-20 ](https://github.com/user-attachments/assets/5a10abe6-8923-44eb-8c1b-4cea87dceace)
    ![admin-des-réseaux-21 ](https://github.com/user-attachments/assets/060cfe51-7ccc-46bf-a798-5d6e2b3c3f7b)
    ![admin-des-réseaux-22 ](https://github.com/user-attachments/assets/63dcc480-cdb3-42e4-8606-c1a6e9dd4291)
    ![admin-des-réseaux-24 ](https://github.com/user-attachments/assets/b1dee670-ca9a-44e9-b917-7dc34831d328)
    ![admin-des-réseaux-25 ](https://github.com/user-attachments/assets/ce46f9c2-cd73-438c-ba3b-e32ddee36ea7)
    ![admin-des-réseaux-26 ](https://github.com/user-attachments/assets/01d299be-5e12-4a1c-a176-3b14e8cea99a)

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
    ![admin-des-réseaux-27 ](https://github.com/user-attachments/assets/0bebc031-e5d8-4730-9a62-f47a28cc3660)

#### Étape 2 : Configurer les adresses IP

Chaque VM doit avoir une adresse IP spécifique pour pouvoir communiquer sur le réseau.
![admin-des-réseaux-28 ](https://github.com/user-attachments/assets/fa70b713-7f0a-4f0b-8278-d3b76c1d044e)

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

  Suivre l'installation avec les informations ci-dessous
  ![admin-des-réseaux-33 ](https://github.com/user-attachments/assets/600cfc8b-f33b-47ba-84b5-7b50db1c3f78)
  ![admin-des-réseaux-36 ](https://github.com/user-attachments/assets/19585da5-54a4-4c3d-8079-92ffc33476b9)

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
