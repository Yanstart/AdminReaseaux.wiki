

## 1. **Prérequis**

### Introduction  
Cette étape vise à préparer l'environnement de stockage nécessaire pour les fichiers ISO volumineux et à assurer une base propre pour le déploiement des machines virtuelles.

### Étapes :
1. **Nettoyage de l'espace de stockage** :  
   - Videz l'espace de stockage des disques locaux des hyperviseurs.
   - Supprimez l'espace de stockage ZFS existant.

2. **Création d'un stockage de type Directory** :  
   - Créez un **Directory** sur l’hyperviseur.
   - Créez un **Directory** au niveau du Datacenter en activant le contenu "ISO image".



## 2. **Préparation des Machines Virtuelles Windows**

### Introduction  
Cette étape couvre la création et la configuration initiale des machines virtuelles Windows Server nécessaires pour le labo Active Directory.

### Étapes :
1. **Téléchargement des ISOs** :  
   - Nous sommes sensé téléchargez l'ISO de **Windows Server 2022** depuis le lien :  
     [[Télécharger Windows Server 2022](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US)](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US). Mais le prof l'a fait pour nous et l'a mis à dispostion directement dans l'hyperviseur. Il faut juste la télécharger dans le dossier "directory"

2. **Création de deux VM** :  
   - **VM Serveur** : Dédiée au rôle de contrôleur de domaine.  
   - **VM Client** : Dédiée au rôle de poste utilisateur.

3. **Configuration des sous-réseaux** :  
   - Assurez-vous que les deux VM sont dans des sous-réseaux distincts. en les connectant au même switch (Lan)
   - Utilisez le pare-feu installé précédemment ( nous utiliserons un routeur Linux pour segmenter les VLANs par ce que nous n'avons pas encore de vlan).

4. **Drivers VirtIO** :  
   - Téléchargez l'ISO des drivers VirtIO pour le matériel virtuel (Dans notre cas il est à télécharger dans "directory"):  
     [[Télécharger les Drivers VirtIO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso).



## 3. **Installation et Configuration du Contrôleur de Domaine**

### Introduction  
Cette étape consiste à installer Windows Server, configurer le réseau, et promouvoir la VM en tant que contrôleur de domaine.

### Étapes :
1. **Installation de Windows Server 2022** :
   - Déployez Windows Server sur la VM Serveur.
   - Configurez le fuseau horaire et le mot de passe administrateur.

2. **Configuration IP Statique** :  
   - Définissez une adresse IP statique pour le serveur dans le sous-réseau approprié.
       panneau de configuration > Réseau et configuration > Propriétés 
       Dessactivez la configuration auto (DHCP) et configurez l'ip manuellement

3. **Installation des rôles et fonctionnalités** :  
   - Installez les rôles suivants :  
     - **Active Directory Domain Services (AD DS)**  
     - **DNS**  
     - **DHCP**  
     - **File Sharing**

4. **Promotion en Contrôleur de Domaine** :  
   - Promouvez le serveur en tant que contrôleur de domaine avec un domaine de type `stu32.lab`.

5. **Vérification de l'Installation** :  
   - Utilisez les commandes :  
     ```bash
     dcdiag
     dcdiag /test:DNS
     ```

---

## 4. **Configuration Fonctionnelle du Contrôleur de Domaine**

### Introduction  
Cette étape vise à configurer les services DNS, DHCP et NTP pour assurer le bon fonctionnement du domaine.

### Étapes :
1. **Configuration du Service DNS** :  
   - Assurez-vous que le service DNS est configuré pour le domaine.

2. **Configuration du Service DHCP** :  
   - Configurez une plage d’adresses IP pour les clients (lan).

3. **Configuration du Service NTP** :  
   - Synchronisez le serveur avec un serveur NTP public (ex. : `time.windows.com`).



## 5. **Gestion de l’Active Directory avec ADUC**

### Introduction  
L’outil **Active Directory Users and Computers (ADUC)** permet de gérer les objets du domaine.

### Étapes :
1. **Création des OU (Organizational Units)** :  
   - Créez les OU suivantes :  
     - **Utilisateurs**  
     - **Groupes**  
     - **Ordinateurs**

2. **Création d’un Utilisateur** :  
   - Créez un utilisateur dans l’OU **Utilisateurs**.

3. **Création d’un Groupe** :  
   - Créez un groupe nommé **Étudiants** dans l’OU **Groupes**.

4. **Ajout de l’Utilisateur au Groupe** :  
   - Ajoutez l’utilisateur créé au groupe **Étudiants**.

---

## 6. **Configuration du Poste Client**

### Introduction  
Configurer le poste client pour rejoindre le domaine et tester les fonctionnalités de l’Active Directory.

### Étapes :
1. **Configuration DNS du Poste Client** :  
   - Définissez le contrôleur de domaine comme serveur DNS.

2. **Rejoindre le Domaine** :  
   - Ajoutez le poste client au domaine créé.

3. **Déplacer le Poste Client** :  
   - Déplacez le poste client dans l’OU **Ordinateurs** via ADUC.

4. **Connexion avec le Compte Utilisateur** :  
   - Testez la connexion au poste client avec le compte utilisateur créé.



## 7. **Gestion des Stratégies de Groupe (GPO)**

### Introduction  
Les **Group Policy Objects (GPO)** permettent d’appliquer des configurations centralisées aux utilisateurs et ordinateurs du domaine.

### Étapes :
1. **Création de GPO pour les Paramètres NTP** :  
   - Configurez une GPO pour synchroniser l’heure via NTP.

2. **Politique de Complexité des Mots de Passe** :  
   - Appliquez une politique de mots de passe complexes.

3. **Autorisation RDP pour le Groupe Étudiants** :  
   - Configurez une GPO pour autoriser l’accès à distance (RDP) pour les membres du groupe **Étudiants**.



## 8. **Questions et Réponses**

1. **FSMO (Flexible Single Master Operations)**
FSMO représente un concept fondamental dans Active Directory : ce sont des rôles spéciaux qui permettent de gérer des opérations critiques dans le système. Imaginez ces rôles comme des responsabilités spécifiques qui sont attribuées à différents contrôleurs de domaine, un peu comme des chefs d'équipe ayant chacun une mission particulière. Il existe cinq rôles FSMO, chacun avec une fonction précise :

Le Schema Master est comme l'architecte qui supervise la structure de l'annuaire. Le Domain Naming Master agit comme un gestionnaire qui contrôle l'organisation des domaines. Le RID Master est tel un distributeur d'identifiants uniques pour chaque élément du domaine. Le PDC Emulator joue le rôle de chef d'orchestre pour la synchronisation du temps et la gestion des mots de passe. Enfin, l'Infrastructure Master est comme un coordonnateur qui maintient les liens entre les différents domaines.

2. **GPO (Group Policy Object)**
Une GPO peut être vue comme un ensemble de règles qu'on crée une fois et qui s'appliquent automatiquement à tous les utilisateurs ou ordinateurs choisis dans le réseau. C'est comme un règlement intérieur automatisé : au lieu de configurer chaque ordinateur individuellement, on définit des règles centralisées qui s'appliquent automatiquement. Par exemple, on peut imposer un fond d'écran d'entreprise ou empêcher l'accès à certains programmes d'un seul coup.

3. **Security Group vs Distribution Group et leurs portées**
Pour comprendre la différence entre ces groupes, pensons-y ainsi :
   - Un Security Group fonctionne comme un badge d'accès : il détermine qui peut accéder à quelles ressources (fichiers, imprimantes, etc.)
   - Un Distribution Group est plutôt comme une liste de diffusion email : il sert uniquement à envoyer des messages à un groupe de personnes

Les Security Groups peuvent avoir trois niveaux de portée, comme des cercles concentriques d'accès :
   - Global : comme un badge qui ne fonctionne que dans votre bâtiment
   - Domain Local : comme un badge qui peut être donné à des visiteurs d'autres bâtiments, mais uniquement pour des zones spécifiques
   - Universal : comme un badge qui donne accès à tous les bâtiments de l'entreprise



## Conclusion

Ce rapport de labo vous guide à travers la création et la configuration complète d’un Active Directory, avec une documentation détaillée pour chaque étape afin de permettre une reproduction aisée du processus.

