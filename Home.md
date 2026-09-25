Welcome to the Cloud-Security-Risk-Assessment-GRC-Simulation wiki!

**Objectives**

The objective of this project is to simulate a real-world cloud security risk assessment from a Governance, Risk, and Compliance (GRC) perspective using a simple Azure-based lab environment. By assessing a single cloud-hosted virtual machine, the learner will identify critical assets, analyze realistic threat scenarios, evaluate vulnerabilities, and quantify risk using a structured risk scoring methodology. The project also focuses on mapping technical security controls to recognized frameworks such as NIST CSF and CIS Critical Security Controls, and producing a clear, professional GRC-style report that mirrors documentation used by SOC and governance teams in enterprise environments.

**Required Tools / Prerequisites**


* Microsoft Azure account (free tier)


* One Azure virtual machine (Windows Server or Windows 10/11)


* Excel or Google Sheets


First go to azure.microsoft.com/free and sign up for Azure free

<img width="2269" height="1115" alt="image" src="https://github.com/user-attachments/assets/6e327028-6ad6-418d-84d6-c00b7a224549" />


 Sign in with a Microsoft account (create one if needed)


Complete identity verification:


* Supported credit or debit card (no charges unless you upgrade)




* Phone number (SMS verification)




5. After signing up, access the Azure Portal at https://portal.azure.com


Note: Azure's free tier provides enough credits to complete this lab. If you encounter region availability or VM quota issues, choose a nearby region or a smaller VM size.


VM setup

1. Search for and create a resource group

<img width="1152" height="1152" alt="image" src="https://github.com/user-attachments/assets/8ec65c72-0993-4b41-9f0e-6e7a183fb142" />

   - Create the resource group with the following information.
          Subscription: Default
          Resource Group Name: GRC-Lab
          Region: Nearest Region (US-West2)

<img width="1025" height="1161" alt="image" src="https://github.com/user-attachments/assets/c7fbe6e8-8091-4417-9588-8b05e10d2ed8" />


2. Once the group has been created we will now make the virtual machine by searching in the top bar.

<img width="1096" height="1156" alt="image" src="https://github.com/user-attachments/assets/2dfbdc3c-f06c-493d-a29d-60df6c939f0b" />

   For the virtual machine fill out the fields required as is.
Subscription: Default   
Resource group: GRC-Lab   
VM name: GRC-WIN-VM01   
Region: your nearest region (EG. US-West2)   
Image: Windows Server 2022 Datacenter   
Size: Dc1s_v3 (low-cost, sufficient for lab use)   
Administrator Account   
Username: azureadmin   
Password: Strong password (save it)   
Inbound Ports   
Public inbound ports: Allow selected ports   
Allowed ports: RDP (3389)   

Click Review + Create

Once created we will connect to the VM that we made.

<img width="1134" height="1269" alt="image" src="https://github.com/user-attachments/assets/72b52203-1842-4f57-96df-9a5f7f2ad5e9" />


Once we have downloaded the RDP file and connected to the VM using the credentials that we setup in the previous step. You should see the desktop 

<img width="2065" height="1354" alt="image" src="https://github.com/user-attachments/assets/9ab2bd03-5c58-47a2-8479-4040e90e8636" />

Step 1: Identify Assets, Threats, and Vulnerabilities (Core GRC Skill)

This is the most important step in GRC. If Step 1 is weak, everything else falls apart. We’ll do this in three layers: Assets, Threats, and Vulnerabilities

This step answers three critical questions:

● What do we care about?
● What could harm it?
● Why could that harm succeed?

1. Identify Assets (What Are We Protecting?)
Think: “What would hurt if compromised?”
How to Do This
1. Navigate to:
     ○ Virtual Machines → GRC-WIN-VM01
2. Look at:
     A. Settings → Operating System
     B. Confirm the operating system running on the VM

<img width="1152" height="1242" alt="image" src="https://github.com/user-attachments/assets/68db4218-d543-46c5-ab43-07a4a37fb3eb" />

3. Open Networking --> Netowork Setting --> Rules --> Open Ports

<img width="2267" height="1130" alt="image" src="https://github.com/user-attachments/assets/9d4c7b75-1067-42e5-bf69-c5f1858ffaf2" />

Identify the accessible services that increase the attack surface of our VM

4. Admin Accounts: Operations → Run Command → Choose RunPowerShellScript →
Type Get-LocalUser and click Run

<img width="2292" height="1293" alt="image" src="https://github.com/user-attachments/assets/3754e4db-a679-4f5c-ab13-71d509a4c736" />

Identify the privleged accounts with elevated access to the system

4. Assessing Public Exposure
    - Is this VM accessible from the internet?

Think beyond hardware. **Assets include anything attackers want or can abuse.**

### Identified Assets

| Asset Category | Asset | Why It Matters |
| :--- | :--- | :--- |
| Compute | Azure VM (Windows Server 2022) | Hosts data & services |
| Identity | Local Admin Account | Full system control |
| Network | Public IP & RDP Port | Entry point for attackers |
| Cloud Control | Azure Subscription | Management & billing access |
| OS | Windows Services | Vulnerable if unpatched |

If it holds value, grants access, or provides privilege, it’s an asset. Assets are not limited to servers; accounts, access pathways, and cloud permissions are also considered.


1. Indetify Threats (What Could Go Wrong?)

Threats answer: “What could realistically go wrong?”
How to Think About Threats

Ask:
● Who would attack this?
● How would they access it?
● What attacks are common in the wild?

### Identified Threats for the assets listed above

| Asset | Threat Scenario |
| :--- | :--- |
| Public RDP | Internet brute-force attacks |
| Admin account | Password compromise |
| OS | Exploitation of known vulnerabilities |
| Azure account | Unauthorized configuration changes |
| Logs | Undetected malicious activity |

3. Identify Vulnerabilities (Why the Threat Could Work)
Vulnerabilities are weaknesses, not attacks.
How to Identify Vulnerabilities

A. Review Azure NSGs (Network Security Groups)

In GRC-WIN-VM01 → go to Networking → Network Settings
When reviewing the configuration, check that a Network Security Group (NSG) is
attached to either the network interface or the subnet. Make sure that RDP (TCP port
3389) is allowed in the inbound port rules, with the source set to 'Any' or 'Internet' the action set to 'Allow'. 

**Note: Allowing RDP (TCP port 3389) to access the internet
increases the risk of brute-force and credential-based attacks and should be
documented as a security risk.

<img width="1821" height="1152" alt="image" src="https://github.com/user-attachments/assets/884b64b7-ed26-4dbb-a301-028ff6a5d3bd" />


B. Check the Authentication Method.
    Inside the VM: Open Computer Management → Local Users and Groups → Users
           ● Confirm:
           ○ azureuser exists
           ○ Member of the Administrators group

<img width="1577" height="1166" alt="image" src="https://github.com/user-attachments/assets/cfe4a50b-4390-4733-8539-691a1b90b736" />

C. Confirm monitoring is enabled
    You need to check if both Azure monitorng and OS-level monitoring are enabled

       -Azure Monitoring
               - In Azure go the GRC-WIN-VM01 and selecting monitoring on the left hand side

If monitoring is not enabled it will prompt you to enable it.

<img width="2209" height="1191" alt="image" src="https://github.com/user-attachments/assets/3aee0dab-6d25-4a66-805a-4b190d29dcaf" />


        -OS Level Logging
              - Inside the VM follow these steps
                   - Windows key --> Event Viewer --> Windows Logs --> Security
                   - Confirm the logs are being generated

<img width="1947" height="1447" alt="image" src="https://github.com/user-attachments/assets/ef220f56-ea90-4b36-8acc-736169beace0" />
