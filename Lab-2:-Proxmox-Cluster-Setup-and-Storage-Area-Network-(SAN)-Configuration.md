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

- IP: 10.250.HYPID.GID and 10.250.HYPID.2GID
- Interface: Linked to SAN network
- MTU: Set to 9000

### 2. migration bridge

- IP: 10.250.GID.GID and 10.250.GID.2GID
- Interface: Connected to migration network

### 3. lan bridge

- IP: no IP required
- Enable VLANs
- Interface: Connected to lan network

_**Note:**_ Don't forget to apply changes.

## 4. Cluster Creation

To set up the cluster:

### 1. Create Cluster on the first hypervisor

- Navigate to _Datacenter > Cluster > Create Cluster_.
- Use the migration bridge for the cluster network.

### 2. Join Cluster from the second hypervisor

Use _Datacenter > Cluster > Join Information_ from the first hypervisor to retrieve details.

## 5. Configuring the SAN

### 5.1 iSCSI Setup

#### 1. In _Datacenter > Storage > Add > iSCSI_

- Portal IP: 10.250.HYPID.1
- Set Nodes to All.

### 5.2 Creating LVM on iSCSI Storage

#### 1. Add LVM

- Select the iSCSI disk as base storage.
- Assign the volume name with your group number.
- Set Shared to enabled, ensuring it’s available on all nodes.

## 6. Validation

### 1. Ping Test

- Confirm network connectivity between VMs on the new bridges.

### 2. VM Migration

- Migrate a VM to the new LVM storage.
- Confirm connectivity post-migration with another ping test.
