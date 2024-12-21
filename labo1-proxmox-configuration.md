# de machines vituelles

## Qu'est-ce qu'un hyperviseur ?

Un **hyperviseur** est un logiciel qui permet d'exécuter plusieurs machines virtuelles sur un même ordinateur physique. Il est couramment utilisé dans les **centres de données** pour gérer les ressources et assurer la flexibilité dans l'allocation des serveurs.

## Configuration initiale

L'objectif est maintenant de configurer l'hyperviseur pour gérer les machines virtuelles et le réseau.

### Étape 1 : Connexion à la machine "jump"

Utilisez **Remote Desktop Connection** pour accéder à la machine "jump" : `193.190.65.82:33893`.

> Une machine "jump" est un point d'entrée sécurisé permettant d'accéder à d'autres systèmes sur un réseau privé. Elle sert de passerelle.
> ![image](https://github.com/user-attachments/assets/96ca1a92-b6da-4903-a989-f09db7ce5806)

### Étape 2 : Accéder à l'interface web de Proxmox

- Ouvrez un navigateur sur "jump" et accédez à **<https://172.16.0.32:8006>**.
- Acceptez le certificat auto-signé.
  ![admin-des-réseaux-7 ](https://github.com/user-attachments/assets/3b72f94f-3515-4f58-8520-76eff5c197da)
  Utiliser le login créé sur proxmox à l'installation
  ![admin-des-réseaux-8 ](https://github.com/user-attachments/assets/afc02d8e-6da4-41da-bd01-2824c2de4550)
  ![admin-des-réseaux-10 ](https://github.com/user-attachments/assets/b2339a49-3aa1-40d0-97e3-184302873ca2)

### Étape 3 : Création des bridges réseau

- Naviguez vers **Datacenter > hyp-stu-32 > Network**.
- Vous verrez le bridge existant `vmbr0` (accès Internet).
- Créez deux nouveaux bridges :
  - **vmbr1** : utilisez les paramètres par défaut.
  - **vmbr2** : utilisez également les paramètres par défaut.
    > Un **bridge** est un composant réseau qui agit comme un commutateur virtuel pour connecter plusieurs machines sur le même réseau.
    > ![admin-des-réseaux-11 ](https://github.com/user-attachments/assets/4ab60fe1-b3c6-447c-b859-6eb3a2b9ab7d)

### Étape 4 : Création d'un volume ZFS en RAID 1

- Allez dans **Datacenter > hyp-stu-32 > Disks**.
- Créez un volume ZFS en **RAID 1** avec les deux disques disponibles (nommé **VMs**).
  > Le **RAID 1** est une configuration qui duplique les données sur deux disques pour plus de sécurité. En cas de panne d'un disque, les données restent accessibles sur l'autre.
  > ![admin-des-réseaux-13 ](https://github.com/user-attachments/assets/61d77c75-3a6d-4fa9-8898-f1111d06b5af) > ![admin-des-réseaux-14 ](https://github.com/user-attachments/assets/743a4b38-94c4-4244-91ef-5e7dbacb7330)

### Étape 5 : Télécharger l'ISO de Debian 12

- Dans **Datacenter > hyp-stu-32 > local > ISO**, cliquez sur **Download from URL** et entrez l'URL de l'image ISO de **Debian 12**.
  > Un fichier **ISO** est une copie d'un disque de démarrage, souvent utilisé pour installer des systèmes d'exploitation comme **Debian**, une version populaire de Linux.
  > ![admin-des-réseaux-15 ](https://github.com/user-attachments/assets/39e177e5-0c04-453f-ac0c-06e2a056f7e9) > ![admin-des-réseaux-16 ](https://github.com/user-attachments/assets/77c6eef7-d7d0-417c-bd9c-02b7fcff3982)
