cette version du rapport est issue de recherche et nous servira de support pour nous guider nous même à la realisation du labo
## Groupe : 32  
### Contributeurs :  
- **Nicolas Biermez (Karitchi)**  
- **YANDO FOTSO Noël Junior (Yanstart)**  

## Introduction

Ce laboratoire a pour objectif d’explorer le **monitoring d’infrastructure** à travers l’installation et la configuration de **LibreNMS** sur une machine Linux. LibreNMS est une solution de surveillance réseau basée sur le protocole **SNMP (Simple Network Management Protocol)**, qui permet de collecter des informations sur les appareils du réseau pour les afficher et les analyser. Le monitoring est essentiel pour garantir la performance, la disponibilité et la sécurité d’une infrastructure réseau.

Le labo vous guidera dans l’installation de LibreNMS et l’ajout de vos hôtes **Proxmox** à surveiller. Une synthèse approfondie des concepts liés à SNMP sera également réalisée, avec des captures Wireshark commentées pour une meilleure compréhension.

---

## 1. **Prérequis**

### Introduction

Avant de commencer l’installation de LibreNMS, il est nécessaire de préparer l’infrastructure requise. Assurez-vous d’avoir un environnement Proxmox fonctionnel avec deux hôtes en cluster et une connectivité Internet.

### Étapes

1. **Infrastructure Proxmox** :  
   - Deux hôtes Proxmox configurés en cluster.  
   - Capacité à déployer des machines virtuelles.  

2. **Système Linux pour LibreNMS** :  
   - Une VM sous **Ubuntu**, **CentOS**, ou **Debian** avec accès Internet.  
   - Ressources recommandées :  
     - **CPU** : 2 cœurs  
     - **RAM** : 2 Go  
     - **Stockage** : 20 Go  

---

## 2. **Installation de LibreNMS**

### Introduction

LibreNMS peut être installé de différentes manières : en utilisant des packages sur une distribution Linux, via un container Docker, ou directement sur Proxmox via un fichier OVA. Nous choisirons l’installation des packages sur une VM Linux pour une meilleure compréhension des composants.

### Étapes

1. **Création d’une VM Linux** :  
   - Créez une VM avec les paramètres suivants :  
     - **Nom** : `librenms-server`  
     - **OS** : Ubuntu 22.04  
     - **CPU** : 2 cœurs  
     - **RAM** : 2 Go  
     - **Disque** : 20 Go  

2. **Installation des dépendances** :  
   Connectez-vous à la VM et exécutez les commandes suivantes pour installer les dépendances nécessaires :

   ```bash
   sudo apt update
   sudo apt install -y curl wget unzip nginx mariadb-server mariadb-client \
       php php-fpm php-cli php-gd php-mysql php-snmp php-xml php-zip php-curl \
       php-mbstring snmp snmpd rrdtool git fping whois python3
   ```

3. **Téléchargement de LibreNMS** :  

   ```bash
   cd /opt
   sudo git clone https://github.com/librenms/librenms.git
   sudo chown -R librenms:librenms /opt/librenms
   ```

4. **Configuration de MySQL** :  

   ```bash
   sudo mysql -u root -p
   ```

   Créez une base de données pour LibreNMS :

   ```sql
   CREATE DATABASE librenms CHARACTER SET utf8 COLLATE utf8_unicode_ci;
   CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
   GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
   FLUSH PRIVILEGES;
   EXIT;
   ```

5. **Installation de LibreNMS** :

   ```bash
   sudo su - librenms
   ./scripts/composer_wrapper.php install --no-dev
   ```

6. **Configuration Web** :  
   Configurez **Nginx** pour héberger LibreNMS et redémarrez les services.

7. **Accès à l’interface Web** :  
   - Accédez à LibreNMS via : `http://<adresse-IP>/install.php`  
   - Suivez les instructions pour finaliser l’installation.

---

## 3. **Ajout des Hôtes Proxmox à LibreNMS**

### Introduction

Après avoir installé LibreNMS, l’étape suivante consiste à ajouter vos hôtes Proxmox pour les monitorer via SNMP.

### Étapes

1. **Configuration SNMP sur Proxmox** :  
   Connectez-vous à vos hôtes Proxmox et installez le service SNMP :

   ```bash
   sudo apt install snmpd
   ```

   Modifiez le fichier de configuration SNMP :

   ```bash
   sudo nano /etc/snmp/snmpd.conf
   ```

   Ajoutez les lignes suivantes pour configurer la communauté :

   ```
   rocommunity public
   syslocation "Datacenter EPHEC"
   syscontact "admin@ephec.be"
   ```

   Redémarrez le service SNMP :

   ```bash
   sudo systemctl restart snmpd
   ```

2. **Ajout des Hôtes à LibreNMS** :  
   - Connectez-vous à l’interface LibreNMS.  
   - Allez dans **Devices > Add Device**.  
   - Entrez l’adresse IP de vos hôtes Proxmox.  
   - Configurez la communauté SNMP (`public`).  
   - Cliquez sur **Add Device**.

---

## 4. **Synthèse des Concepts SNMP**

### Introduction

Le **Simple Network Management Protocol (SNMP)** est un protocole de gestion réseau permettant de collecter et d’organiser des informations sur des appareils réseau. Voici les principaux concepts de SNMP.

### Concepts Clés

1. **OID (Object Identifier)** :  
   - Identifie de manière unique un paramètre à surveiller.  
   - Exemple : `.1.3.6.1.2.1.1.5.0` pour le nom de l’appareil.

2. **MIB (Management Information Base)** :  
   - Base de données hiérarchique contenant des informations sur les objets gérés.

3. **Authentification et Community** :  
   - **Community** : Identifiant utilisé pour l’accès en lecture ou en écriture.  
   - Exemple : `public` pour une lecture seule.

4. **SNMPv3** :  
   - Sécurise les communications avec **authentification** et **chiffrement**.

5. **SNMP Traps** :  
   - Notifications envoyées par les appareils pour signaler des événements.

---

## 5. **Captures Wireshark Commentées**

### Introduction

Wireshark permet d’analyser le trafic SNMP pour visualiser les requêtes et réponses entre LibreNMS et les hôtes Proxmox.

1. **Requête SNMP** :  
   - Capture d’une requête GET pour interroger le nom d’hôte (`OID .1.3.6.1.2.1.1.5.0`).

2. **Réponse SNMP** :  
   - Réponse contenant le nom de l’hôte (`proxmox-01`).

3. **Trap SNMP** :  
   - Capture d’un Trap SNMP signalant un événement système.

---

## Conclusion

Ce rapport décrit l’installation et la configuration de LibreNMS pour le monitoring d’hôtes Proxmox via SNMP. Il explique également les concepts clés de SNMP avec des exemples concrets. Grâce à cette documentation, un informaticien débutant peut déployer et utiliser LibreNMS pour surveiller une infrastructure réseau.

---