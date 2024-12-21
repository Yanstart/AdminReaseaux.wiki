# documentation

## Groupe : 32

### Contributeurs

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

  > Le login nous donne accès à une seule des machines (hyp-03 dans notre cas) car notre numéro de groupe commence par le chiffre 3

  ```bash
  passwd
  ```

  ![image](https://github.com/user-attachments/assets/5059268e-3250-4249-a44c-26f8511092d4)

  > Pourquoi changer le mot de passe ? Il est crucial de sécuriser l'accès aux systèmes. Les mots de passe par défaut sont souvent connus et doivent être changés pour éviter les intrusions.

#### Étape 2 : Démarrer la machine virtuelle HYP-STU-321

- Sélectionnez **HYP-STU-321** dans l'interface de gestion.
- Cliquez sur **start** pour démarrer la machine.
  > Démarrer une machine virtuelle revient à allumer un ordinateur. La différence est qu'ici, la machine n'est qu'un logiciel qui simule le matériel d'un vrai ordinateur.

#### Étape 3 : Installation de Proxmox

Suivez les instructions de l'installateur graphique :

> Choississez le mode grafique et suivez les instructions en utilisant les données ci-dessous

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
  ![admin-des-réseaux-2 ](https://github.com/user-attachments/assets/14b9fdf6-b779-4c30-a549-cf005332adbd)

L'installation de Proxmox peut prendre plusieurs minutes. Une fois terminée,

---

## 2. Configuration de l'hyperviseur

### Qu'est-ce qu'un hyperviseur ?

Un **hyperviseur** est un logiciel qui permet d'exécuter plusieurs machines virtuelles sur un même ordinateur physique. Il est couramment utilisé dans les **centres de données** pour gérer les ressources et assurer la flexibilité dans l'allocation des serveurs.

### Configuration initiale

L'objectif est maintenant de configurer l'hyperviseur pour gérer les machines virtuelles et le réseau.

#### Étape 1 : Connexion à la machine "jump"

Utilisez **Remote Desktop Connection** pour accéder à la machine "jump" : `193.190.65.82:33893`.

> Une machine "jump" est un point d'entrée sécurisé permettant d'accéder à d'autres systèmes sur un réseau privé. Elle sert de passerelle.
> ![image](https://github.com/user-attachments/assets/96ca1a92-b6da-4903-a989-f09db7ce5806)

#### Étape 2 : Accéder à l'interface web de Proxmox

- Ouvrez un navigateur sur "jump" et accédez à **<https://172.16.0.32:8006>**.
- Acceptez le certificat auto-signé.
  ![admin-des-réseaux-7 ](https://github.com/user-attachments/assets/3b72f94f-3515-4f58-8520-76eff5c197da)
  Utiliser le login créé sur proxmox à l'installation
  ![admin-des-réseaux-8 ](https://github.com/user-attachments/assets/afc02d8e-6da4-41da-bd01-2824c2de4550)
  ![admin-des-réseaux-10 ](https://github.com/user-attachments/assets/b2339a49-3aa1-40d0-97e3-184302873ca2)

#### Étape 3 : Création des bridges réseau

- Naviguez vers **Datacenter > hyp-stu-32 > Network**.
- Vous verrez le bridge existant `vmbr0` (accès Internet).
- Créez deux nouveaux bridges :
  - **vmbr1** : utilisez les paramètres par défaut.
  - **vmbr2** : utilisez également les paramètres par défaut.
    > Un **bridge** est un composant réseau qui agit comme un commutateur virtuel pour connecter plusieurs machines sur le même réseau.
    > ![admin-des-réseaux-11 ](https://github.com/user-attachments/assets/4ab60fe1-b3c6-447c-b859-6eb3a2b9ab7d)

#### Étape 4 : Création d'un volume ZFS en RAID 1

- Allez dans **Datacenter > hyp-stu-32 > Disks**.
- Créez un volume ZFS en **RAID 1** avec les deux disques disponibles (nommé **VMs**).
  > Le **RAID 1** est une configuration qui duplique les données sur deux disques pour plus de sécurité. En cas de panne d'un disque, les données restent accessibles sur l'autre.
  > ![admin-des-réseaux-13 ](https://github.com/user-attachments/assets/61d77c75-3a6d-4fa9-8898-f1111d06b5af)
  > ![admin-des-réseaux-14 ](https://github.com/user-attachments/assets/743a4b38-94c4-4244-91ef-5e7dbacb7330)

#### Étape 5 : Télécharger l'ISO de Debian 12

- Dans **Datacenter > hyp-stu-32 > local > ISO**, cliquez sur **Download from URL** et entrez l'URL de l'image ISO de **Debian 12**.
  > Un fichier **ISO** est une copie d'un disque de démarrage, souvent utilisé pour installer des systèmes d'exploitation comme **Debian**, une version populaire de Linux.
  > ![admin-des-réseaux-15 ](https://github.com/user-attachments/assets/39e177e5-0c04-453f-ac0c-06e2a056f7e9)
  > ![admin-des-réseaux-16 ](https://github.com/user-attachments/assets/77c6eef7-d7d0-417c-bd9c-02b7fcff3982)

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
