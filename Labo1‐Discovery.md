Yann Vandermeulen, Khasan Aktamirov, Xavier Devis, Arnaud Roquet
# Presentation of our infrastructure

<img width="1005" height="686" alt="Capture d'écran 2025-10-24 094510" src="https://github.com/user-attachments/assets/916019fa-3e28-4e0e-9831-98f9d745e815" />

### Legend
* Internet : Représente Internet.
* fwnu0001 : Pare-feu principal assurant la protection de la connexion Internet vers le réseau interne.
* hyp-01 : Host physique global contenant l'ensemble de l'infrastructure virtualisée.
* stuWan : Réseau WAN intermédiaire utilisé pour la communication sécurisée via firewall.
* fwns0501 : Pare-feu secondaire protégeant le segment réseau pour les machines virtuelles et Management.
* stuVmNet : Segment réseau dédié aux machines virtuelles.
* stuMgm : Réseau de management pour les opérations d'administration depuis le serveur de gestion.
* jmps0001 : Serveur de gestion (Jump Server) permettant l'administration distante et sécurisée de l'infrastructure.
* hyps0501 : Hyperviseur hébergeant les machines virtuelles. `Adresse IP : 172.31.80.12`
* VM : Machines virtuelles déployées sur l'hyperviseur, connectées au réseau « stuVmNet ».



# Pfsense :

• Assign the interface attached to stuWan to WAN

• Assign the interface attached to stuMgm to LAN

• Assign the last interface to OPT1


Results: 

We added our ip addresses:
>    172.31.90.12/24  for our WAN

>    172.31.80.212/24 for our LAN

>    10.12.0.254/24 for OPT2 (added later)


<img width="1358" height="789" alt="image" src="https://github.com/user-attachments/assets/0dc56449-b8bd-43f6-b074-e481b3dc08ec" />

### Configuring VLAN 120 and adding OPT2 as interface:

<img width="1884" height="888" alt="image" src="https://github.com/user-attachments/assets/7e4274b8-7949-44b4-97e2-f47d36350ddd" />


### Configuring OPT2

Adding `10.12.0.254` as IPV4 address in subnetmask /24


<img width="1893" height="1227" alt="image" src="https://github.com/user-attachments/assets/4dad4a24-83d4-43cd-9212-5790a4275751" />

### Firewall configuration

Setup of the firewall rule for IPV4

<img width="2188" height="726" alt="image" src="https://github.com/user-attachments/assets/1ab354c3-619c-4aa5-949b-968012e716d0" />

Enabling et setup of the DHCP server on OPT2
> Adresses pool range from `10.12.0.50` to `10.12.0.100`

<img width="1701" height="1071" alt="image" src="https://github.com/user-attachments/assets/1a19a720-e2e3-464a-8f51-c1c1b52b79b0" />

# Proxmox Installation ans Setup

The ip address of our Hypervisor 1 has been set to `172.31.80.12` with as gateway and DNS `172.31.80.254`, our fqdn is `hyps1201.lab.ephec-ti.be`

<img width="757" height="179" alt="image" src="https://github.com/user-attachments/assets/7ef5da91-93bf-44c9-8441-c6db48521d55" />

We proceeded to setup the `vmnets` network and linked it to our ens19 interface `stuVmNet` :

<img width="480" height="223" alt="image" src="https://github.com/user-attachments/assets/ea925be0-78f7-4279-914f-5af773dbfe65" />

Then created a ZSF volume of 17.8 GB in mirror mode :

<img width="429" height="257" alt="image" src="https://github.com/user-attachments/assets/5d1183f8-e761-49f1-98d0-58cc47ce4bcc" />

After that we installed the [iso image](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso) of debian for the VM : 

<img width="261" height="88" alt="image" src="https://github.com/user-attachments/assets/65f70054-db24-49bd-8f0a-4f3d16c4328e" />

We then created a Vlan network interface using `Create Linux Vlan` with the same tag that was setup in the firewall (120) with the address `10.12.0.254`

<img width="481" height="248" alt="image" src="https://github.com/user-attachments/assets/c2230eec-5119-4d61-a334-2990a1eb1b65" />

Ping test : 

<img width="591" height="154" alt="image" src="https://github.com/user-attachments/assets/1b6f5553-c5bf-427b-8d56-650d66df4203" />

Finally, we created a virtual machine based on the iso image downloaded earlier

<img width="766" height="583" alt="image" src="https://github.com/user-attachments/assets/babd9685-3a22-4a22-ae0e-f955f275271f" />

And the VM is ready to be used 

<img width="779" height="546" alt="image" src="https://github.com/user-attachments/assets/1a5d2f83-f6c2-43ad-86f1-fff18d7b549d" />

A look on the completed network interfaces : 

<img width="957" height="275" alt="image" src="https://github.com/user-attachments/assets/30f927b6-c7d3-4601-9fb1-401a2c970284" />







