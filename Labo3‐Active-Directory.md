# Labo3‐Active Directory
**Author** : Xavier Devis, Yann Vandermeulen, Arnaud Roquet
**Date** : 24-11-25

---

## Infrastructure Overview
same as last time. we just replaced the VM by two VM windows server. One is domain controler and the other is client.
![Diagram Description](https://github.com/user-attachments/assets/8248498c-2e84-4cf5-b882-b8b613bc5ab9)

## 1. Introduction
In this lab, we will build a functional Active Directory environment. This involves connecting two Windows Virtual Machines (one Server, one Client) on Proxmox, configuring them to communicate, and establishing a Domain.

### What is Active Directory?
Active Directory (AD) is a Microsoft directory service used to manage Windows domain networks. It acts as a central database for resources (users, computers, printers).
* **Authentication:** Proves who you are.
* **Authorization:** Determines what you are allowed to do.

### Key Terminology (FSMO Roles)
* **Schema Master:** Manages the structure (schema) of the AD.
* **Domain Naming Master:** Manages adding/removing domains in the forest.
* **RID Master:** Assigns unique IDs to objects (Security Principals).
* **PDC Emulator:** Handles password changes, time synchronization, and Group Policy (GPO) edits.
* **Infrastructure Master:** Updates cross-domain object references.

---

## 2. Infrastructure & Prerequisites

### Storage Setup
Before starting, ensure you have space for the ISOs and VMs.
1.  **Clean up:** Remove unused ZFS storage if necessary.
2.  **Provision:** Create a directory on the hypervisor and add it via Datacenter > Storage.

### Network Topology
We will use a specific VLAN to isolate our AD environment.
* **Hypervisor:** hyps1201
* **VLAN ID:** 120, 110
* **Subnet:** `192.168.x.0/24` (Replace x with your assigned subnet)

| Machine Role | OS | IP Address | DNS Server |
| :--- | :--- | :--- | :--- |
| **DC-Server** | Windows Server 2019/2022 | `192.168.x.10` | `127.0.0.1` |
| **Client** | Windows 10/11 | `192.168.x.20` | `192.168.x.10` |

> **Note:** The Client **MUST** use the Server's IP as its DNS server to find the Domain.

---

## 3. Phase 1: Server Installation & Configuration

### 3.1 VM Creation
Create two VMs on Proxmox:
1.  **Server VM:** Install Windows Server (Desktop Experience).
2.  **Client VM:** Install Windows 10/11.
*Ensure both VMs are on the created VLAN bridge.*

### 3.2 Initial Server Config
Before installing AD, prepare the server:
1.  **Rename Computer:** Go to System Properties and rename the server to `AD-SRV` (or similar). **Restart**.
2.  **Static IP:** Configure the Ethernet adapter with the static IP defined in the table above.

### 3.3 Installing Active Directory Domain Services (AD DS)
1.  Open **Server Manager**.
2.  Click **Manage** > **Add Roles and Features**.
3.  Click *Next* until you reach **Server Roles**.
4.  Check **Active Directory Domain Services**.
5.  Accept the required features and click **Next** through to **Install**.

### 3.4 Promoting to Domain Controller
Once installed, you will see a notification flag in Server Manager.
1.  Click **"Promote this server to a domain controller"**.
2.  Select **Add a new forest**.
3.  **Root Domain Name:** Enter your domain (e.g., `labo.local` or `groupXX.he2b`).
4.  **DSRM Password:** Set a strong password for recovery.
5.  **DNS Options:** Ignore the warning "A delegation for this DNS server cannot be created" (this is normal for a new root).
6.  **NetBIOS Name:** Accept the default (e.g., `LABO`).
7.  **Paths:** Keep defaults for Database, Log files, and SYSVOL.
8.  **Prerequisites Check:** Ensure it passes (green checkmark) and click **Install**.
9.  The server will automatically reboot.

---

## 4. Phase 2: Organization (Users & OUs)

After the reboot, log in as `ADMINISTRATOR` (Domain Admin).

### 4.1 Create an Organizational Unit (OU)
1.  Open **Active Directory Users and Computers** (via Tools).
2.  Right-click your domain (`labo.local`) > **New** > **Organizational Unit**.
3.  Name it `IT-Department` (or similar).

### 4.2 Create a User
1.  Right-click the new `IT-Department` OU > **New** > **User**.
2.  **First Name:** John
3.  **Logon Name:** `john.doe`
4.  **Password:** Set a compliant password (e.g., `P@ssword123`).
    * *Uncheck* "User must change password at next logon" for this lab.

---

## 5. Phase 3: Client Configuration & Joining

Move to the **Client VM**.

### 5.1 Network Configuration
1.  Open Network Adapter settings.
2.  Set the IPv4 configuration manually:
    * **IP:** `192.168.x.20`
    * **Subnet:** `255.255.255.0`
    * **Gateway:** (Leave empty if no router, or use your gateway)
    * **Preferred DNS:** `192.168.x.10` (**Crucial Step**: This points to your Server).

### 5.2 Connectivity Test (Ping & DNS)
Before attempting to join the domain, strict network connectivity must be established.

1.  Open **Command Prompt (CMD)** on the Client VM.
2.  Test connection to the Server's IP:
    ```powershell
    ping 192.168.x.10
    ```
3.  **Crucial Step:** Test DNS resolution. Ping the domain name directly:
    ```powershell
    ping labo.local
    ```
    * **Success:** The ping replies with the IP address of your server (`192.168.x.10`).
    * **Failure:** If it says "Request timed out" or "Host not found", check your **Preferred DNS** setting in the network adapter (Step 5.1). It *must* be the Server's IP.

> **Tip:** If the ping works by IP but fails by name, your Client is not querying the AD Server for names. Fix the DNS IP on the client network adapter.

### 5.3 Joining the Domain
Once connectivity is confirmed, join the Client to the domain.

1.  On the Client, right-click the **Start Button** and select **System**.
2.  On the right side (or bottom), click **Advanced system settings**.
3.  Go to the **Computer Name** tab and click the **Change...** button.
4.  Under "Member of", select **Domain**.
5.  Type your domain name (e.g., `labo.local`) and press **OK**.
6.  **Authentication Prompt:** A window will pop up asking for credentials.
    * **User:** `Administrator`
    * **Password:** (The password you set for the Domain Controller Administrator).
7.  If successful, you will see a message: *"Welcome to the labo.local domain."*
8.  Click OK. You will be prompted to **Restart** the machine. Do it immediately.

---

## 6. Phase 4: Verification & Login

After the Client VM reboots, you need to verify that the Active Directory integration works by logging in with a domain user (not a local account).

### 6.1 Logging in as a Domain User
1.  On the login screen, do **not** log in as the local user (e.g., "User" or "Admin").
2.  Click **Other User** in the bottom left corner.
3.  In the user field, type the account created in Phase 2:
    * Format: `DomainName\UserName` (e.g., `LABO\john.doe`)
    * Or simply: `john.doe@labo.local`
4.  Enter the password (`P@ssword123`).

### 6.2 Verifying the Session
Once the desktop loads, verify the connection type:

1.  Open **CMD**.
2.  Type the following command:
    ```powershell
    whoami
    ```
    * *Expected Output:* `LABO\john.doe` (This confirms you are logged in via AD).
3.  Check the logon server:
    ```powershell
    set l
    ```
    * Look for `LOGONSERVER=\\AD-SRV` (This confirms the specific Domain Controller that authenticated you).

---


### oui ki

<img width="2092" height="1540" alt="image" src="https://github.com/user-attachments/assets/46dfd824-748f-464e-9958-bbeefdffb789" />


## Impossible to work from home

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/8d7c5938-b9db-46ca-9b8b-88079279d5a9" />
