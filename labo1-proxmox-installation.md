# Installation de Proxmox dans une Machine Virtuelle

## Qu'est-ce que Proxmox ?

**Proxmox** est un logiciel open-source puissant qui permet la **virtualisation** et la **gestion de conteneurs**. Il offre une interface conviviale pour créer et gérer facilement des machines virtuelles (VM). Proxmox est particulièrement populaire dans les **centres de données** (où sont stockés les serveurs d'entreprises) et les **serveurs domestiques**. Installer Proxmox dans une machine virtuelle est une excellente manière d'apprendre le fonctionnement des infrastructures modernes de virtualisation.

## Étapes d'Installation

### 1. Préparation

Avant de commencer, assurez-vous d'être connecté au réseau de l'EPHEC pour accéder à la machine virtuelle **HYP-STU-321**, qui sera utilisée pour l'installation de Proxmox.

### 2. Connexion à l'Hyperviseur Distant

- **Adresse de l'hyperviseur** : `hyp-03.lssystem.be`
- **Identifiants de connexion** :

  - **Nom d'utilisateur** : `stu32`
  - **Mot de passe** : `Test1234`

  **Important** : Changez immédiatement le mot de passe après votre première connexion pour des raisons de sécurité.

  ![image](https://github.com/user-attachments/assets/5059268e-3250-4249-a44c-26f8511092d4)

### 3. Démarrer la Machine Virtuelle HYP-STU-321

- Dans l'interface de gestion, sélectionnez la machine **HYP-STU-321**.
- Cliquez sur **Start** pour démarrer la machine.

  > **Remarque** : Démarrer une machine virtuelle équivaut à allumer un ordinateur physique. Cependant, la machine virtuelle fonctionne uniquement sur des logiciels qui simulent le matériel d'un ordinateur.

### 4. Configuration de Proxmox

Une fois la machine virtuelle démarrée, suivez les instructions de l'installateur graphique :

> Choisissez le mode graphique et suivez les instructions en utilisant les données ci-dessous :

- **Pays** : Belgique
- **Fuseau horaire** : CET (Central European Time)
- **Disposition du clavier** : Français (Belgique)
- **Mot de passe** : Choisissez un mot de passe sécurisé.
- **Adresse e-mail** : Indiquez une adresse e-mail valide pour recevoir les notifications système.
- **Disque** : Sélectionnez le disque de 8 Go pour l'installation.
- **Adresse IP** : `172.16.0.32/24` (Ceci permet d'identifier un appareil sur un réseau)
- **Passerelle** : `172.16.0.1` (Le routeur qui connecte le réseau à Internet)
- **DNS** : `1.1.1.1` (Cloudflare, un service DNS qui résout les noms de domaine en adresses IP)
- **Nom de domaine complet (FQDN)** : `hyp-stu-32.ephec.lab`
- **Interface réseau** : Sélectionnez l'interface appropriée pour le réseau principal.

![admin-des-réseaux-2](https://github.com/user-attachments/assets/14b9fdf6-b779-4c30-a549-cf005332adbd)

### 5. Installation

L'installation de Proxmox peut prendre plusieurs minutes. Une fois l'installation terminée, vous serez redirigé vers l'interface de gestion de Proxmox, où vous pourrez commencer à créer et à gérer vos machines virtuelles.
