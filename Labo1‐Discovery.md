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






