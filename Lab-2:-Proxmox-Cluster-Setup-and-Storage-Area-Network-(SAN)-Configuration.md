# Overview

This lab aims to set up a cluster using two Proxmox hypervisors and configure a Storage Area Network (SAN) for shared virtual machine (VM) storage. The main objectives are to enhance load balancing, high availability, scalability, and centralized management across virtualized resources.

## Goals

- Establish a two-node Proxmox cluster.
- Configure SAN with iSCSI storage for shared access across nodes.
- Validate VM migration between nodes for high availability and load distribution.

## 1. Introduction to Clustering and SAN

### 1.1 Clustering

A cluster consists of multiple hypervisors functioning as a single entity, providing several advantages:

- Load Balancing: Distributes VMs across nodes to optimize resources.
- High Availability: Allows automatic migration of VMs if a hypervisor fails.
- Scalability: Easy addition or removal of hypervisors.
- Centralized Management: A cluster often operates under a centralized management system.

### 1.2 Storage Area Network (SAN)

SAN provides network-based storage accessible at a low level, simulating direct-attached storage. It offers benefits for cluster environments by ensuring shared, resilient access to virtual storage resources.

Main SAN Protocols:

> Fibre Channel: High-speed, low-latency, lossless network.
> iSCSI: Uses standard TCP/IP for easier deployment in smaller networks.
> References:

## Addressing table (HYP-stu-321)

| Numéro d'interface | Interface Linux (Nom) | Adresse MAC       | Bridge associé | Type   |
|--------------------|-----------------------|--------------------|----------------|--------|
| 1                  | enp6s18               | BC:24:11:78:CA:DA | mgmt           | Manuel |
| 2                  | enp6s19               | BC:24:11:F2:87:62 | mig            | Manuel |
| 3                  | enp6s20               | BC:24:11:6A:18:D1 | san            | Manuel |
| 4                  | enp6s21               | BC:24:11:D2:68:C0 | lan            | Manuel |
| 5                  | vmbr0                 | N/A                | N/A            | Statique |
| 6                  | lan                   | N/A                | N/A            | Manuel |
| 7                  | migration             | N/A                | N/A            | Statique |
| 8                  | san                   | N/A                | N/A            | Statique |

## Addressing table (stu32)
> I'll add the mac addresses later as the site is down.

| Interface   | Type           | IP Address       | Gateway     | Bridge Associé |
|-------------|----------------|------------------|-------------|----------------|
| enp6s18     | Carte réseau   | N/A              | Non         | vmbr0          |
| enp6s19     | Carte réseau   | N/A              | Non         | migration      |
| enp6s20     | Carte réseau   | N/A              | Non         | san            |
| enp6s21     | Carte réseau   | N/A              | Non         | lan            |
| lan         | Linux Bridge   | N/A              | Non         | enp6s21        |
| migration   | Linux Bridge   | 10.250.32.232/24 | Non         | enp6s19        |
| san         | Linux Bridge   | 10.250.3.232/24  | Non         | enp6s20        |
| vmbr0       | Linux Bridge   | 172.16.0.232/24  | 172.16.0.1  | enp6s18        |


[Storage area network - Wikipedia](https://en.wikipedia.org/wiki/Storage_area_network)
[iSCSI - Wikipedia](https://en.wikipedia.org/wiki/ISCSI)

## 2. Prerequisites

Ensure you have:

Two Debian VMs prepared in the previous lab.
Two Proxmox hypervisors, where one is newly installed for this cluster.

### 2.1 Repository Setup for Proxmox

By default, Proxmox uses paid repositories. To configure free repositories:

1. Remove files in /etc/apt/sources.list.d/\*
2. Replace /etc/apt/sources.list by the following:

```txt
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
deb http://security.debian.org/debian-security bookworm-security main contrib
```

## 3. Network Preparation

Configure network bridges for each hypervisor:

### 1. san bridge

- IP: 10.250.3.32 and 10.250.3.32
- Interface: Linked to SAN network
- MTU: Set to 9000

### 2. migration bridge

- IP: 10.250.3.32 and 10.250.3.32
- Interface: Connected to migration network

### 3. lan bridge

- IP: no IP required
- Enable VLANs
- Interface: Connected to lan network

_**Note:**_ Don't forget to apply changes.
These configurations should look like this. You can use the addressing table to check this.

#### Hyperviseur hyp-stu-321
![image](https://github.com/user-attachments/assets/57457ed8-ef6a-4bf3-9aac-6f51a5780f2e)

#### Hyperviseur stu32
![image](https://github.com/user-attachments/assets/e4d38b66-c4e2-4406-889e-d7fb53ee5fce)

## 4. Cluster Creation

To set up the cluster:

### 1. Create Cluster on the first hypervisor

- Navigate to _Datacenter > Cluster > Create Cluster_.
- Use the migration bridge for the cluster network.

### 2. Join Cluster from the second hypervisor

Use _Datacenter > Cluster > Join Information_ from the first hypervisor to retrieve details.
![image](https://github.com/user-attachments/assets/7b24745c-338b-4575-9621-6db289ce24dc)
![image](https://github.com/user-attachments/assets/effcb025-49ce-4fd4-a7f9-877c11e62fcc)

![image](https://github.com/user-attachments/assets/213c5699-41bc-43be-af59-889a73ac1a8e)

## 5. Configuring the SAN

### 5.1 iSCSI Setup

#### 1. In _Datacenter > Storage > Add > iSCSI_
> iSCSI (Internet Small Computer Systems Interface) is a protocol for transferring data between our storage devices over an IP network. It encapsulates SCSI commands in TCP/IP packets. It allows us to access remote disks as if they were local, which is particularly useful in our proxmox VE virtualisation environment in combination with lvm for logical disk flexibility.

![image](https://github.com/user-attachments/assets/dfae84ad-c83c-4f16-8cf2-8b463aabc30c)
![image](https://github.com/user-attachments/assets/0e830606-f986-410a-8cfc-8b07cb9131ef)

- Portal IP: 10.250.32.1
- Set Nodes to All.

### 5.2 Creating LVM on iSCSI Storage

#### 1. Add LVM

- Select the iSCSI disk as base storage.
- Assign the volume name with your group number.
- Set Shared to enabled, ensuring it’s available on all nodes.
![image](https://github.com/user-attachments/assets/638d1e0c-9f2c-4db7-8cb3-165e20da72fd)

## 6. Validation

### 1. Ping Test

- Confirm network connectivity between VMs on the new bridges.

### 2. VM Migration

- Migrate a VM to the new LVM storage.
- Confirm connectivity post-migration with another ping test.
