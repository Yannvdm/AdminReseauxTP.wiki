# Labo3‐Active Directory
**Author** : Xavier Devis, Yann Vandermeulen, Arnaud Roquet
**Date** : 24-11-25

---

## Introduction
We will continue to build an Active Directory in this lab from our initial setup. The task involves connecting our two Proxmox servers to act as one entity and setting up shared storage to enable advanced features like live migration.

## Infrastructure Overview
same as last time. we just replaced the VM by two VM windows server. One is domain controler and the other is client.
![Diagram Description](https://github.com/user-attachments/assets/8248498c-2e84-4cf5-b882-b8b613bc5ab9)

## Core Concepts

### What is Active Directory?
Active Directory (AD) is a directory service from Microsoft used to manage Windows domain networks. It acts as a central database, storing information about network resources like users, computers, printers, and groups. This service serves two main purposes:

* **Authentication:** Proves the identity of a user or computer.
* **Authorization:** Determines what resources the user can access after logging in.

### The Importance of Active Directory
Active Directory is used to establish centralized control over the entire network. It allows administrators to manage the infrastructure from one central location, effectively acting as the "brain" of the network.


## Prerequisites
Before starting the lab, we need to ensure there is enough storage space for the necessary ISO files. To do this, you can:
* Remove existing ZFS storage space.
* Create a directory on the hypervisor and define it as storage at the Datacenter level.

## 1. Windows Installation
We begin by installing two Virtual Machines on **Hypervisor 1 (hyps2201)**.

Both VMs will run **Windows Server**, but they will perform different roles:
1. **Server:** Will act as the Domain Controller.
2. **Client:** Will act as a standard workstation.

> **Note:** These two VMs must be located in **separate subnets**.

## Installation Steps
### 1. Step Name
Description of the first step.

> **Note:** Use blockquotes like this for important extra information or warnings.

![Screenshot Description](https://link-to-your-screenshot.png)



### oui ki

<img width="2092" height="1540" alt="image" src="https://github.com/user-attachments/assets/46dfd824-748f-464e-9958-bbeefdffb789" />


## Impossible to work from home

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/8d7c5938-b9db-46ca-9b8b-88079279d5a9" />
