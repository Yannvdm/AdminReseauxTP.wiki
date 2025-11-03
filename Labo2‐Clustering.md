# Presentation of our infrastructure

<img width="1182" height="919" alt="image" src="https://github.com/user-attachments/assets/8248498c-2e84-4cf5-b882-b8b613bc5ab9" />

### Legend
* Internet: Represents the Internet.
* fwnu0001: Main firewall ensuring protection of the Internet connection to the internal network.
* hyp-01: Global physical host containing the entire virtualized infrastructure.
* stuWan: Intermediate WAN network used for secure communication through the firewall.
* fwns0501: Secondary firewall protecting the network segment for virtual machines and management.
* stuVmNet: Network segment dedicated to virtual machines.
* stuMgm: Management network for administrative operations from the management server.
* jmps0001: Management server (Jump Server) allowing remote and secure administration of the infrastructure.
* hyps0501: Hypervisor hosting virtual machines. IP Address: 172.31.80.12
* VM: Virtual machines deployed on the hypervisor, connected to the "stuVmNet" network.
* stuSan: Network dedicated to shared storage (SAN) between the hypervisors, allowing both hosts to access the same iSCSI disks with an MTU of 9000.


To correctly start this lab, we have setup a second proxmox on the second hypervisor, we set it up like last time for our Hyps1201 [Installation](https://github.com/Yannvdm/AdminReseauxTP/wiki/Labo1%E2%80%90Discovery#proxmox-installation-ans-setup)

### Our Network configuration : 

- hyps1201 (Node 1) IP: 172.31.80.12/24

- hyps1202 (Node 2) IP: 172.31.80.112/24

- Gateway & DNS: 172.31.80.254 (unchanged)

- FQDN: hyps1202.lab.ephec-ti.be

<img width="1320" height="960" alt="image" src="https://github.com/user-attachments/assets/2ab474a9-9c8c-4f38-88fa-4533dd381ee9" />

## Bridges Setup

Bridge `san` for the san communication, set up with a MTU of 9000

<img width="497" height="294" alt="image" src="https://github.com/user-attachments/assets/28f9da27-11a2-4fa5-8342-aabeff799236" />

Bridge `migration` for vm migration between the two hypervisors

<img width="738" height="399" alt="image" src="https://github.com/user-attachments/assets/7b096f91-1f61-4af3-86d8-7e1e5b88e952" />

Bridge `vmnet` for inter vm communication

<img width="622" height="342" alt="image" src="https://github.com/user-attachments/assets/a4d2bcc0-4f55-4295-87c4-ea5cb6468d9a" />

The process is repeated on `hyps1202`, example of the final network setup :

<img width="1590" height="610" alt="image" src="https://github.com/user-attachments/assets/3ebbc64e-58d8-46a5-addf-8394bf6a2aa0" />

## Creation of the Cluster

We configured our `hyps1201` as the cluster leader and used the `migration` bridge for the cluster network and a cluster ID of 12. 
After putting the join information into the `hyps1202` cluster configuration, our two hypervisors are cluster configured

<img width="1515" height="321" alt="image" src="https://github.com/user-attachments/assets/6a15343e-1fa3-449e-beb5-5419d372c18c" />

Configure the migration setting to use our `migration` bridge

<img width="562" height="39" alt="image" src="https://github.com/user-attachments/assets/7c0e5ea7-d7ac-4005-a9c3-525e67dc03a5" />

## ISCSI Configuration

The iscsi has been configured with the `10.250.0.203` ip address for our group `12`

<img width="723" height="299" alt="image" src="https://github.com/user-attachments/assets/c3e39801-6f7d-48df-9fdb-49e7db21469e" />

## LVM Configuration

We then proceeded to setup the LVM with our ISCI as our base storage and our allocated group base volume `12` with the `shared` option enabled

<img width="716" height="410" alt="image" src="https://github.com/user-attachments/assets/180b9f99-3a80-403f-93c1-696313b19b2c" />

# Validation

With the two VM that are functioning correctly and can ping each other, we are going to try and migrate the second VM

Functioning ping before migration :

<img width="1492" height="908" alt="image" src="https://github.com/user-attachments/assets/714edf4b-edf5-4d67-93cc-3a81617f73aa" />

Functioning ping during and after migration : 

<img width="2361" height="929" alt="image" src="https://github.com/user-attachments/assets/62ea08d3-cdb3-4664-a452-c624b264dd9e" />

It works !









