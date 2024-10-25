copie de notion et de recherche on devra le relire pour se rassurer de n'avoir omis aucune étape; en ajoutant progressivement les captures d'écran.

# TP d'Administration des Réseaux - Installation de Proxmox et Configuration de Machines Virtuelles

## Groupe: 32
### Contributeurs:
- Nicolas Biermez (Karitchi)
- YANDO FOTSO Noël Junior (Yanstart)

## Introduction
L'objectif de ce TP est de vous familiariser avec l'hyperviseur "bare metal" Proxmox Virtual Environment (PVE), qui permet de créer et gérer des machines virtuelles (VMs) sur un serveur physique. Vous allez configurer une infrastructure réseau simulée comprenant un Proxmox installé sur une machine virtuelle centrale et trois autres VMs Debian. Le but est que ces machines puissent communiquer entre elles via des bridges réseau et accéder à Internet, avec l'une des VMs jouant le rôle de routeur.

À la fin du TP, vous aurez une infrastructure complète composée de :
- Un Proxmox installé sur la machine virtuelle HYP-STU-321.
- Trois VMs Debian (debian-01, debian-02, debian-03) avec des configurations réseau spécifiques.
- Trois bridges (vmbr0 pour l'accès à Internet, vmbr1 et vmbr2 pour la connectivité locale).

Le TP a pour but de vous faire comprendre comment fonctionne la virtualisation de type "bare metal", comment configurer des réseaux virtuels et interconnecter plusieurs systèmes. Vous découvrirez également les bases du routage avec Linux en utilisant Debian comme système d'exploitation pour les machines virtuelles.

---

## 1. Installation de Proxmox dans une machine virtuelle
### Objectif
Installer Proxmox sur la machine HYP-STU-321 pour transformer cette machine en un hyperviseur capable de gérer d'autres VMs. Cette étape est essentielle pour préparer l'infrastructure de virtualisation sur laquelle nous allons travailler.

#### Étapes

1. **Connexion à l’hyperviseur distant**
   - **Pourquoi ?** Pour accéder à la machine virtuelle HYP-STU-321 qui servira d'hôte pour Proxmox. Il faut se connecter au réseau de l'EPHEC car l'accès est restreint à ce réseau.
   - **Comment ?**
     - Adresse : `hyp-03.lssystem.be`.
     - Utilisateur : `stu32`.
     - Mot de passe : `Test1234` (Changez-le dès la première connexion pour plus de sécurité).
       ```bash
       passwd  # Commande pour changer le mot de passe
       ```

2. **Démarrage de la machine HYP-STU-321**
   - **Pourquoi ?** Nous devons démarrer cette machine virtuelle pour procéder à l'installation de Proxmox.
   - **Comment ?** Dans le menu de gauche, sélectionnez `HYP-STU-321` et cliquez sur le bouton **Allumer**.

3. **Installation de Proxmox**
   - **Pourquoi ?** Proxmox sera utilisé pour créer et gérer les VMs dans ce TP.
   - **Comment ?** 
     - Suivez l'assistant d'installation.
     - **Configuration à entrer :**
       - Pays : Belgique.
       - Fuseau horaire : CET.
       - Clavier : Français (Belgique).
       - Mot de passe : Choisissez un mot de passe sécurisé.
       - Adresse e-mail : Fournissez une adresse pour recevoir les notifications du système.
       - Disque : Utilisez le disque de 8 Go.
       - Adresse IP : `172.16.0.32/24`.
       - Passerelle : `172.16.0.1`.
       - DNS : `1.1.1.1`.
       - Nom de domaine complet (FQDN) : `hyp-stu-32.ephec.lab`.
       - Interface réseau : Sélectionnez l'interface principale.

#### Conclusion
À ce stade, Proxmox est installé et prêt à être configuré. Nous avons créé les fondations de notre environnement de virtualisation.

---

## 2. Préparation de l'hyperviseur virtuel
### Objectif
Configurer l'hyperviseur pour le rendre opérationnel en créant les bridges réseau et en préparant les disques pour les machines virtuelles. Ces bridges vont simuler des switchs réseau auxquels les VMs seront connectées.

#### Étapes

1. **Connexion à la machine "jump"**
   - **Pourquoi ?** Cette machine vous permet d'accéder à l'interface web de Proxmox depuis le réseau EPHEC.
   - **Comment ?**
     - Utilisez "Remote Desktop Connection" pour vous connecter à l'adresse `193.190.65.82:33893`.

2. **Accéder à l'interface web de Proxmox**
   - **Pourquoi ?** Pour gérer les configurations réseau et les machines virtuelles de manière centralisée.
   - **Comment ?** 
     - Ouvrez un navigateur sur la machine "jump" et accédez à `172.16.0.32:8006`.
     - Acceptez le certificat auto-signé.

3. **Création des bridges réseau**
   - **Pourquoi ?** Les bridges (vmbr0, vmbr1, vmbr2) sont nécessaires pour connecter les VMs au réseau. Ils agissent comme des switchs virtuels.
   - **Comment ?** 
     - Allez dans **Network**.
     - Créez les bridges `vmbr1` et `vmbr2` avec les paramètres par défaut. `vmbr0` existe déjà pour fournir un accès à Internet.
     - Activez le support VLAN sur les bridges pour segmenter le réseau si nécessaire.

4. **Créer un volume ZFS en RAID 1**
   - **Pourquoi ?** Le stockage ZFS permet une gestion efficace des disques avec une redondance pour les données.
   - **Comment ?**
     - Dans **Disks**, sélectionnez les deux disques et créez un volume ZFS nommé `VMs`.

5. **Télécharger l'ISO de Debian 12**
   - **Pourquoi ?** L'ISO sera utilisé pour l'installation du système d'exploitation sur les VMs.
   - **Comment ?**
     - Allez dans **Datacenter > hyp-stu-32 > local > ISO** et téléchargez l'ISO de Debian 12 en utilisant l'URL fournie par le professeur.

#### Conclusion
Votre hyperviseur est prêt pour la création des VMs. Vous disposez maintenant d'un environnement réseau de base et d'un stockage configuré.

---

## 3. Création de machines virtuelles dans l'hyperviseur
### Objectif
Créer trois VMs Debian qui seront connectées aux bridges réseau. Chaque VM aura une configuration réseau différente pour simuler un environnement multi-segments.

#### Étapes

1. **Créer debian-01**
   - **Pourquoi ?** Cette VM sera utilisée pour simuler un poste sur le réseau `vmbr0`.
   - **Comment ?**
     - Cliquez sur **Create VM**.
     - **Paramètres :**
       - Node : `hyp-stu-32`.
       - VM ID : `101`.
       - Nom : `debian-01`.
       - OS : Debian 12.
       - Disque : `4 Go` sur `VMs`.
       - CPU : `4 cœurs`.
       - RAM : `2000 Mo`.
       - Réseau : Bridge `vmbr0`.

2. **Créer debian-02**
   - **Pourquoi ?** Cette VM simule un autre poste, mais sur un réseau différent (`vmbr1`).
   - **Comment ?** Répétez les étapes ci-dessus, en connectant la VM au bridge `vmbr1`.

3. **Créer debian-03**
   - **Pourquoi ?** Cette VM jouera le rôle de routeur, interconnectant les réseaux `vmbr0`, `vmbr1`, et `vmbr2`.
   - **Comment ?**
     - Ajoutez trois interfaces réseau pour les trois bridges.

#### Conclusion
Vos trois VMs sont créées et prêtes pour l'installation du système d'exploitation Debian.

---

## 4. Configuration de Debian 12
### Objectif
Configurer Debian 12 sur les VMs pour qu'elles puissent communiquer et être routées via debian-03.

#### Étapes

1. **Installer Debian sur chaque VM**
   - **Pourquoi ?** Pour avoir un système fonctionnel sur chaque machine.
   - **Comment ?**
     - Suivez l'assistant d'installation.
     - Utilisez l'installation guidée pour partitionner le disque.

2. **Configurer les adresses IP**
   - **Pourquoi ?** Chaque VM doit avoir une adresse IP unique sur son réseau pour communiquer.
   - **Comment ?**
     - **debian-01** : `172.16.0.132/24`, passerelle `172.16.0.1`.
     - **debian-02** : `172.16.1.132/24`, passerelle `172.16.1.1`.
     - **debian-03** : Configurez `172.16.0.1/24`, `172.16.1.1/24`, et `172.16.2.1/24`.

3. **Configurer le routage sur debian-03**
   - **Pourquoi ?** Pour permettre le transfert de paquets entre les différents réseaux.
   - **Comment ?**
     - Activez le routage IP :
       ```bash
       echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
       ```
     - Ajoutez les routes sur debian-01 et debian-02 pour qu'elles utilisent debian-03 comme passerelle.

#### Conclusion
Les VMs sont désormais configurées pour pouvoir communiquer via debian-03. La connectivité réseau entre les différentes VMs est prête pour les tests.

---

## Conclusion générale
Vous avez installé Proxmox, créé une infrastructure de virtualisation et configuré un réseau complet avec des VMs interconnectées. Vous avez appris à manipuler des hyperviseurs, des réseaux virtuels, et à configurer le routage sous Linux pour simuler un environnement de laboratoire réaliste. Ce TP vous a permis de mettre en pratique les concepts de virtualisation, d'administration réseau, et de routage.
