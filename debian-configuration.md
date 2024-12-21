# Configuration de Debian 12

## Objectif

Installer Debian et configurer le réseau pour que les VMs puissent communiquer.

### Étape 1 : Installation de Debian

- Démarrez chaque VM et suivez l'assistant d'installation :
  - **Partitionnement** : "Guided - use entire disk"
  - **Logiciels** : Installez uniquement les utilitaires standard
    ![admin-des-réseaux-27 ](https://github.com/user-attachments/assets/0bebc031-e5d8-4730-9a62-f47a28cc3660)

### Étape 2 : Configurer les adresses IP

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

### Étape 3 : Activer le routage sur debian-03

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
