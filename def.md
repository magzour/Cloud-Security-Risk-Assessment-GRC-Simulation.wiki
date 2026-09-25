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


### D. Assume default OS configuration unless hardened

This assessment assumes that the virtual machine is using a standard Windows Server 2022 setup with no extra security measures beyond what Azure and the operating system provide by default. There are no custom Group Policies, CIS benchmarks, or security standards in place. Windows Defender and Windows Firewall are turned on with their default settings, and no additional host-based security measures have been added unless specified.

#### Identified Vulnerabilities

| Asset | Vulnerability | Why It Matters |
| :--- | :--- | :--- |
| Virtual Machine (VM) | RDP exposed to the internet | Increases attack surface |
| Authentication | No MFA | Password compromise risk |
| Operating System (OS) | Default hardening | Common exploit target |
| Monitoring | No SIEM | Attacks may go unnoticed |
| Identity | Single admin | No accountability |

You don’t need to exploit anything. If something can be abused, it represents a


## Step 2: Assign Risk Scores (Quantifying Risk)

After identifying security observations (e.g., exposed RDP, local admin usage, limited monitoring), the next step is to quantify risk. Risk scoring translates technical weaknesses into a format that leadership and stakeholders can understand and prioritize. Instead of saying something is “high risk” subjectively, we apply a repeatable scoring model.

### Risk Scoring Method

* **Likelihood:** 1 (Low) → 5 (High) – How probable it is that the threat will occur?
* **Impact:** 1 (Low) → 5 (High) – The severity of damage if the threat is realized
* **Risk Score:** Likelihood × Impact

This model allows risks to be compared consistently, even across different assets or threat types.

| Asset | Vulnerability | Why It Matters |
| :--- | :--- | :--- |
| Virtual Machine (VM) | RDP exposed to the internet | Increases attack surface |
| Authentication | No MFA | Password compromise risk |
| Operating System (OS) | Default hardening | Common exploit target |
| Monitoring | No SIEM | Attacks may go unnoticed |
| Identity | Single admin | No accountability |

---

### A. How to Assign Likelihood

Likelihood measures how realistic a threat is in the current environment.

When assigning likelihood, consider:
* **Exposure:** Is the asset accessible from the internet (e.g., public IP, open RDP)?
* **Threat prevalence:** Is this a commonly observed attack technique?
* **Ease of exploitation:** Does it require advanced skills, or can it be automated?
* **Existing controls:** Are preventive or detective controls already in place?

> **Example:**  
> Public RDP endpoints are frequently targeted by automated brute-force attacks, making the likelihood of compromise high, even if no breach has occurred yet.

---

### B. How to Assign Impact

Impact measures the consequence if the threat is successfully exploited.

When assigning impact, ask:
* Would this result in data loss or data exposure?
* Could it lead to full system or domain compromise?
* Would it cause service downtime or operational disruption?
* Could it impact compliance, reputation, or customer trust?

Impact scores are typically higher when the affected asset has elevated privileges or broad access.

---

### Risk Register (Core GRC Artifact)

| Asset | Threat | Likelihood | Impact | Risk Score | Justification |
| :--- | :--- | :---: | :---: | :---: | :--- |
| RDP | Brute-force attack | 4 | 4 | 16 | Public Exposure |
| Admin | Credential compromise | 3 | 5 | 15 | Full System Control |
| OS | Unpatched vulnerabilities | 3 | 4 | 12 | Common Windows Attack |
| Azure | Privilege misuse | 2 | 5 | 10 | High Impact |
| Logs | Undetected attack | 3 | 3 | 9 | Delayed Responses |

**Why this matters:** This step shows how to turn technical findings into business risks. It explains how to use a clear and reasonable approach to assess risks and prioritize solutions based on their impact, rather than just fear. It also highlights how to create the security documents that leaders and auditors expect. Even in a lab setting, this method reflects how real organizations assess, record, and support their security choices.

---

## Step 3: Map Controls to Policies & Frameworks

Now we answer: *“What controls reduce this risk — and what standards do they satisfy?”*

In this step, the goal is to translate identified technical risks into governance-approved security controls and formally align them with recognized industry frameworks. Rather than proposing ad-hoc fixes, this process ensures that every security control can be justified, audited, and traced back to an established standard such as NIST or CIS.

### Framework Selection

When choosing frameworks for mapping controls, it’s essential to select those that address the specific risks in your environment, such as exposed RDP access, credential theft, lack of logging, unpatched systems, and excessive privileges. The NIST Cybersecurity Framework (CSF) provides a structured, risk-based approach linking vulnerabilities to governance and compliance needs, aiding in justifying security decisions. Meanwhile, the CIS Critical Security Controls offer practical guidance for mitigating common attack vectors. Using these frameworks together ensures that implemented controls are aligned with recognized standards and are auditable, rather than relying on random measures or specific tools.

### Control Identification Process

For each risk identified in your environment, the first step is to select an appropriate security control. Controls can be categorized as preventive, detective, or corrective:

* **Preventive controls** stop attacks before they happen, such as restricting access to critical services or enforcing multi-factor authentication.
* **Detective controls** identify and alert on suspicious or malicious activity, like centralized logging or intrusion detection.
* **Corrective controls** help mitigate the impact after an incident occurs, such as applying patches or restoring compromised systems.


## Step 3: Map Controls to Policies & Frameworks

Now we answer: *“What controls reduce this risk — and what standards do they satisfy?”*

In this step, the goal is to translate identified technical risks into governance-approved security controls and formally align them with recognized industry frameworks. Rather than proposing ad-hoc fixes, this process ensures that every security control can be justified, audited, and traced back to an established standard such as NIST or CIS.

### Framework Selection

When choosing frameworks for mapping controls, it’s essential to select those that address the specific risks in your environment, such as exposed RDP access, credential theft, lack of logging, unpatched systems, and excessive privileges. The NIST Cybersecurity Framework (CSF) provides a structured, risk-based approach linking vulnerabilities to governance and compliance needs, aiding in justifying security decisions. Meanwhile, the CIS Critical Security Controls offer practical guidance for mitigating common attack vectors. Using these frameworks together ensures that implemented controls are aligned with recognized standards and are auditable, rather than relying on random measures or specific tools.

### Control Identification Process

For each risk identified in your environment, the first step is to select an appropriate security control. Controls can be categorized as preventive, detective, or corrective:

* **Preventive controls** stop attacks before they happen, such as restricting access to critical services or enforcing multi-factor authentication.
* **Detective controls** identify and alert on suspicious or malicious activity, like centralized logging or intrusion detection.
* **Corrective controls** help mitigate the impact after an incident occurs, such as applying patches or restoring compromised systems.

After selecting a control, map it to an industry framework to ensure it is auditable, traceable, and aligned with best practices. Focus on whether the control meets the framework’s intent rather than the specific tool used. This approach helps learners convert technical risks into governance-approved actions that are defensible during audits or assessments.

#### Control Mapping Table

| Risk | Security Control | Control Type | Framework |
| :--- | :--- | :--- | :--- |
| RDP attacks | Restrict IP access | Preventive | CIS 4 |
| Credential theft | MFA enforcement | Preventive | NIST PR.AC |
| OS exploits | Patch management | Corrective | CIS 7 |
| No detection | Centralized logging | Detective | NIST DE.CM |
| Privilege misuse | RBAC | Preventive | CIS 5 |

**Explanation:**
* **RDP attacks** are mitigated by restricting inbound access to trusted IP addresses, a preventive control aligned with CIS Control 4, which focuses on secure configuration and controlled network access.
* **Credential theft** is addressed through multi-factor authentication (MFA), a preventive control mapped to NIST PR.AC, which emphasizes strong identity and access management.
* **Operating system exploits** are reduced through patch management, a corrective control aligned with CIS Control 7, ensuring vulnerabilities are remediated on time.
* **Lack of visibility or detection** is mitigated by enabling centralized logging, a detective control mapped to NIST DE.CM, which focuses on continuous monitoring and event detection.
* **Privilege misuse** is controlled through role-based access control (RBAC), a preventive control aligned with CIS Control 5, enforcing least privilege principles.

Effective security controls must align with recognized frameworks rather than individual preferences or tooling choices. In GRC and compliance contexts, traceability and alignment matter more than the specific technologies used to implement a control.

---

## Step 4: Produce a GRC Risk Assessment Report

This step consolidates all your findings—assets, threats, vulnerabilities, risk scores, and controls—into a professional GRC-style report. This mirrors the documentation that SOC, governance, and compliance teams produce in real enterprises.

The report should be clear, structured, and readable by both technical and non-technical stakeholders.

### Risk Assessment Report

#### 1. Executive Summary

This report summarizes the findings of a cloud security risk assessment conducted on a single Azure-hosted virtual machine, from a Governance, Risk, and Compliance (GRC) perspective.

The goal of this assessment is to identify critical assets, evaluate potential threat scenarios, assess vulnerabilities, quantify risks, and recommend security controls that align with recognized industry frameworks.

The assessment identified several medium-to-high risks, primarily related to exposed remote access, the absence of multi-factor authentication (MFA), inadequate operating system hardening, and limited centralized monitoring. Although no active exploitation was detected, these findings highlight common cloud misconfigurations that could be exploited if not addressed.

#### 2. Scope and Environment

**Assessment Scope:**
* Single Azure Virtual Machine
* No additional cloud services or applications included
* Assessment performed from a GRC (non-exploitative) perspective

| Item | Description |
| :--- | :--- |
| Cloud Provider | Microsoft Azure |
| Resource Group | GRC-Lab |
| Virtual Machine Name | GRC-WIN-VM01 |
| Operating System | Windows Server 2022 Datacenter |
| Access Method | Remote Desktop Protocol (RDP) |
| Public Exposure | Yes (Public IP enabled) |
| Administrative Account | azureadmin |

#### 3. Asset, Threat, and Vulnerability Summary

| Asset | Threat | Vulnerability | Why it Matters |
| :--- | :--- | :--- | :--- |
| Azure VM | Brute-force attack | RDP exposed to the internet | Easy entry point for attackers |
| Admin Account | Credential theft | No MFA | Full system compromise possible |
| OS | Exploitation | Default hardening | Common Windows attack vectors |
| Logs | Undetected attacks | No centralized logging | Delayed detection of incidents |
| Azure Subscription | Misconfiguration | Single admin | High-impact if misused |

#### 4. Risk Prioritization

Risks were scored using a standard Likelihood × Impact model.

**Risk Scoring Model:**
* **Likelihood:** 1 (Low) → 5 (High)
* **Impact:** 1 (Low) → 5 (High)
* **Risk Score** = Likelihood × Impact

| Asset | Threat | Likelihood | Impact | Risk Score | Justification |
| :--- | :--- | :---: | :---: | :---: | :--- |
| RDP | Brute-force attack | 4 | 4 | 16 | Public exposure |
| Admin | Credential compromise | 3 | 5 | 15 | Full system control |
| OS | Unpatched vulnerabilities | 3 | 4 | 12 | Common Windows attack |
| Azure | Privilege misuse | 2 | 5 | 10 | High-impact resource |
| Logs | Undetected attack | 3 | 3 | 9 | Delayed response |

#### 5. Security Controls & Compliance Mapping

| Risk | Control | Control Type | Framework |
| :--- | :--- | :--- | :--- |
| RDP attacks | Restrict inbound IP access | Preventive | CIS 4 |
| Credential theft | Enforce MFA | Preventive | NIST CSF PR.AC |
| OS exploits | Patch management | Corrective | CIS 7 |
| Lack of logging | Centralized logging | Detective | NIST CSF DE.CM |
| Privilege misuse | RBAC enforcement | Preventive | CIS 5 |

#### 6. Recommended Mitigation Actions

* Restrict RDP access via Network Security Groups (NSGs) to trusted IP ranges.
* Enable multi-factor authentication (MFA) for all administrative accounts.
* Apply regular operating system patches and updates.
* Enable Azure Monitor or Defender for centralized logging and alerts.
* Implement role-based access control (RBAC) for Azure resources.


Cloud Security Risk Assessment Report
Governance, Risk, and Compliance (GRC)
1. Executive Summary
This report documents the results of a cloud security risk assessment conducted on a
single Azure-hosted virtual machine from a Governance, Risk, and Compliance (GRC)
perspective. The purpose of the assessment is to identify critical assets, evaluate
realistic threat scenarios, assess vulnerabilities, quantify risk, and recommend security
controls aligned with recognized industry frameworks.
The assessment identified multiple medium to high risks, primarily related to exposed
remote access, lack of multi-factor authentication, default operating system hardening,
and limited centralized monitoring. While no active exploitation was observed during the
assessment, these findings reflect common cloud misconfigurations that could be
leveraged by attackers if left unaddressed.
2. Scope and Environment
Assessment Scope
● Single Azure Virtual Machine
● No additional cloud services or applications included
● Assessment performed from a GRC (non-exploitative) perspective
Environment Details
Items Description
Cloud Provider Microsoft Azure
Resource Group GRC-Lab
22
Note: Define what you are assessing. Include the type of VM, OS, access method, and
whether it’s publicly exposed. Think about what is in and out of scope.
3. Asset Identification
The following assets were identified as part of the assessment. Assets include not only
infrastructure, but also identities, access paths, and cloud control mechanisms.
Asset Category Asset Why it Matters
Compute Azure Virtual Machine
Host's operating system and
services
Identity Local Administrator Account Grants full system control
Note: List all valuable resources — not just hardware. Include accounts, network access
points, cloud permissions, and anything attackers could abuse.
4. Threat and Vulnerability Summary
This section links what could go wrong (threats) with why it could succeed
(vulnerabilities).
Asset Threat Vulnerability Why it Matters
Azure VM Brute-force attack
RDP exposed to the
internet
Common automated
attacks
Admin Account Credential theft No MFA
Full system
compromise
23
Note: For each asset, think about realistic threats (what could go wrong) and the
vulnerabilities that make it possible (why it could succeed). Focus on common cloud
attack scenarios.
5. Risk Assessment and Prioritization
Risks were scored using a standard likelihood × impact model to enable consistent
prioritization.
Risk Scoring Model
● Likelihood: 1 (Low) → 5 (High)
● Impact: 1 (Low) → 5 (High)
● Risk Score = Likelihood × Impact
Risk Register Table
Asset Threat Likelihood Impact Risk Score Justification
RDP Brute-force attack 4 4 16 Public exposure
Admin
Account
Credential
compromise 3 5 15
Full system
access
How to Fill Out the Risk Register
This section explains how to fill out the risk register table. The risk register takes the
assets, threats, and vulnerabilities we identify and turns them into measurable risks. This
helps management prioritize and address these risks effectively.
24
A. Asset
List the system, account, service, or access path being assessed. If it provides
access, stores data, or grants control, it should be included as an asset.
Examples:
● RDP (3389)
● Local Administrator Account
● Azure Virtual Machine
● Azure Subscription
● Windows Event Logs
B. Threat
Describe a realistic threat scenario that could impact the asset. Threats should
reflect common, real-world attack techniques seen in enterprise environments.
Examples:
● Brute-force attack
● Credential compromise
● Unauthorized configuration changes
● Exploitation of known vulnerabilities
● Undetected malicious activity
C. Likelihood
Assess the likelihood of the threat occurring in the current environment by
considering factors such as internet exposure, frequency of this attack type, ease
of exploitation, and existing security controls.
Score Description
1 Rare
2 Unlikely
3 Possible
4 Likely
25
5 Almost Certain
D. Impact
Evaluate the severity of impact if the threat is successfully exploited by
considering the following factors: loss of confidentiality, integrity, or availability;
the level of access gained (user vs. administrator); operational disruption; and
potential compliance or reputational damage.
Score Description
1 Minimal Impact
2 Minor Impact
3 Moderate Impact
4 High Impact
5 Critical Impact
E. Risk Score
Calculate the risk score by multiplying likelihood by impact.
Example:
Likelihood 4 × Impact 4 = 16
F. Justification
Provide a brief explanation to support the likelihood and impact scores. This field
is essential for auditability. Justifications for scores must be provided, not
assumed.
Examples:
● “RDP is publicly exposed and commonly targeted by automated
brute-force attacks.”
● “Compromise of an administrator account would grant full system
control.”
26
● “Lack of centralized logging increases time to detect malicious activity.”
6. Security Controls and Compliance Mapping
Identified risks were mapped to preventive, detective, and corrective controls aligned
with recognized frameworks.
Risk Security Control Control Type Framework
RDP attacks
Restrict inbound IP
access Preventive CIS Control 4
Credential theft Enforce MFA Preventive NIST CSF PR.AC
Note: For each identified risk, select controls that reduce it. Categorize them as
Preventive (stop it), Detective (detect it), or Corrective (fix it after it happens). Then map
each control to a recognized framework (e.g., NIST CSF or CIS Controls) to ensure
auditability and governance alignment. Focus on whether the control meets the
framework’s intent, not the specific tool.
7. Recommended Mitigation Actions
The following actions are recommended to reduce overall risk:
● Restrict RDP access via Network Security Groups to trusted IP ranges
● Enable multi-factor authentication for all administrative accounts
● Apply regular operating system patches and updates
● Enable Azure Monitor or Defender for centralized logging and alerts
● Implement role-based access control (RBAC) for Azure resources
Note: Suggest clear, actionable steps to reduce each risk. Make them measurable and
specific, e.g., enable MFA, restrict RDP access, apply patches, enable logging, and
enforce RBAC.
8. Overall Risk Posture
27
Based on the findings, the overall risk posture of the assessed environment is Medium to
High. While the environment is small, the presence of exposed access paths and limited
monitoring significantly increases risk
