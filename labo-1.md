# documentation

## Groupe : 32

### Contributeurs

- **Nicolas Biermez (Karitchi)**
- **YANDO FOTSO Noël Junior (Yanstart)**

## Introduction

Ce TP a pour objectif de vous initier à l'utilisation de l'hyperviseur **Proxmox Virtual Environment (PVE)**, un outil permettant de créer des **machines virtuelles** (ou "VMs"). Une machine virtuelle est un logiciel qui simule le fonctionnement d'un ordinateur, permettant de créer plusieurs systèmes d'exploitation indépendants sur une seule machine physique.

La **virtualisation** consiste à exécuter plusieurs systèmes d'exploitation (comme Windows ou Linux) sur un même ordinateur, ce qui permet d'utiliser les ressources de manière plus efficace. **Proxmox** est un type d'outil appelé **hyperviseur**, qui permet de gérer ces machines virtuelles. Un **hyperviseur "bare metal"** fonctionne directement sur le matériel de l'ordinateur, offrant des performances optimisées par rapport à une solution qui tournerait dans un système d'exploitation.

Vous allez apprendre à configurer une infrastructure réseau composée de Proxmox installé sur une machine virtuelle, ainsi que trois autres VMs Debian (une version de Linux très utilisée). Le but est d'interconnecter ces machines pour permettre la communication réseau et l'accès à Internet, avec l'une des VMs jouant le rôle de **routeur** (un dispositif qui dirige le trafic réseau, comme une boîte qui gère la connexion Internet chez vous).

## 1. [Installation de Proxmox dans une Machine Virtuelle](https://github.com/Yanstart/AdminReaseaux/wiki/labo-1-proxmox-installation)

## 2. [Configuration de Proxmox ](https://github.com/Yanstart/AdminReaseaux/wiki/labo-1-proxmox-configuration)

## 3. [Création de machines virtuelles](https://github.com/Yanstart/AdminReaseaux/wiki/labo-1-virtual-machines-creation)

## 4. [Configuration de Debian 12](https://github.com/Yanstart/AdminReaseaux/wiki/labo-1-debian-configuration)

## Conclusion

Ce TP vous a permis de créer un environnement de virtualisation avec **Proxmox**, de configurer plusieurs machines **Debian**, et de mettre en place un réseau avec routage. Vous avez découvert les concepts de la virtualisation, de la configuration réseau sous **Linux**, et du routage, essentiels dans le domaine des technologies de l'information.

## Bibliographie

- [Documentation officielle Proxmox](https://www.proxmox.com)
- [Debian Network Configuration](https://www.debian.org/doc/manuals/debian-reference/ch05.en.html)
- [Hyperviseur bare metal sur Wikipédia](https://en.wikipedia.org/wiki/Hypervisor)
