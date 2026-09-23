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