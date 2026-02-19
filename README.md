# Enterprise IT Infrastructure Home Lab

## Objective
Deployed a Windows Server virtual machine via VirtualBox, establishing a local domain controller to simulate a corporate IT infrastructure. This lab was built to gain practical, hands-on experience with systems administration, managing user lifecycles, and enforcing network security protocols.

## Technologies Used
* **Hypervisor:** Oracle VirtualBox
* **Operating System:** Windows Server 2022 (Desktop Experience)
* **Core Services:** Active Directory Domain Services (AD DS), DNS, DHCP
* **Management Tools:** Group Policy Management Console (GPMC), Active Directory Users and Computers (ADUC)

---

## Features & Implementation

### 1. Infrastructure Setup & Domain Controller
Provisioned a Windows Server 2022 environment and promoted the server to a primary Domain Controller to centralize network management. Configured static IP addressing and integrated DNS to ensure reliable name resolution and connectivity across the local domain.

<img width="771" height="605" alt="rolesandservers" src="https://github.com/user-attachments/assets/ef8b7776-a4b2-407c-9135-a5d0c56edd18" />

### 2. Identity Management & User Lifecycles
Configured Active Directory to manage user lifecycles and structured the domain using Organizational Units (OUs). Created an `IT Department` OU to logically group users (e.g., Jane Doe) and simulate enterprise-level onboarding and access control.

<img width="883" height="617" alt="ADUC" src="https://github.com/user-attachments/assets/479ebc67-6e0d-4b47-a631-328bc5a7d48e" />

### 3. Security & Group Policy Objects (GPO)
Enforced network security and endpoint standardization by configuring Group Policy Objects (GPOs). Deployed a `Disable Control Panel` policy specifically linked to the `IT Department` OU. This restricts standard user access to critical system settings, mitigating accidental misconfigurations and demonstrating proactive endpoint management.

<img width="965" height="668" alt="gpo" src="https://github.com/user-attachments/assets/6a5cc781-33f8-4701-87be-789dc485b428" />
