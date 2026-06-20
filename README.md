# Azure Networking Lab

## Project Overview

This project demonstrates the implementation of core Azure networking services including Virtual Network (VNet), Subnets, Network Security Groups (NSGs), and Virtual Machines. The objective was to establish secure communication between virtual machines using private IP addresses and validate connectivity within the Azure Virtual Network.

---

## Architecture Diagram

```text
Resource Group
│
└── VNet (10.0.0.0/16)
    │
    ├── web-subnet (10.0.1.0/24)
    │      └── vm-web
    │
    └── app-subnet (10.0.2.0/24)
           └── vm-app

NSG
│
├── Allow RDP (3389)
└── Associated with Subnets
```

---

## Technologies Used

* Microsoft Azure
* Azure Virtual Network (VNet)
* Azure Subnets
* Azure Network Security Groups (NSG)
* Azure Virtual Machines
* Windows Server
* PowerShell

---

## Step 1 - Resource Group Creation

Created a dedicated Resource Group to logically organize all networking resources.

### Screenshot

<img width="1917" height="933" alt="image" src="https://github.com/user-attachments/assets/28f3e37c-6685-48cb-8a5f-fd92401e25da" />


---

## Step 2 - Virtual Network Creation

Created a Virtual Network with address space:

```text
10.0.0.0/16
```

### Screenshot

<img width="1918" height="905" alt="image" src="https://github.com/user-attachments/assets/cc71ad6c-5829-497f-94cd-7c31c1cf55cd" />


---

## Step 3 - Subnet Configuration

Configured two separate subnets:

| Subnet     | Address Range |
| ---------- | ------------- |
| web-subnet | 10.0.1.0/24   |
| app-subnet | 10.0.2.0/24   |

Purpose:

* Network Segmentation
* Security Isolation
* Multi-tier Architecture Design

### Screenshot

<img width="1917" height="883" alt="image" src="https://github.com/user-attachments/assets/e0e595aa-9281-4d61-8bf6-f25f96f7c586" />


---

## Step 4 - Network Security Group (NSG)

Created and configured an NSG to control inbound traffic.

Configured Rule:

| Protocol | Port | Action |
| -------- | ---- | ------ |
| TCP      | 3389 | Allow  |

### Screenshot

<img width="1918" height="885" alt="image" src="https://github.com/user-attachments/assets/a3660541-9c3d-4e02-9a1e-49178938aa8f" />


---

## Step 5 - Virtual Machine Deployment

Created two Windows Server Virtual Machines.

| VM Name | Subnet     |
| ------- | ---------- |
| vm-web  | web-subnet |
| vm-app  | app-subnet |

### Screenshot

<img width="1917" height="875" alt="image" src="https://github.com/user-attachments/assets/c7881892-5b32-4b4e-b706-1b114a65e1f7" />


---

## Step 6 - Private IP Verification

Verified that both virtual machines received private IP addresses from their respective subnets.

### Screenshot

App subnet
<img width="1918" height="886" alt="image" src="https://github.com/user-attachments/assets/d32b7cfd-82cc-4919-b823-4e9d927d1cb1" />
Web subnet
<img width="1918" height="886" alt="image" src="https://github.com/user-attachments/assets/f8c73bec-5504-41f4-ab2d-1eb99013e34b" />



---

## Step 7 - Connectivity Testing

Connected to one virtual machine using Remote Desktop Protocol (RDP).

Used PowerShell command:

```powershell
Test-NetConnection <Private-IP> -Port 3389
```

Example:

```powershell
Test-NetConnection 10.0.1.4 -Port 3389
```

### Result

```text
TcpTestSucceeded : True
```

This confirms:

* VNet Routing Working
* Subnet Communication Working
* NSG Configuration Correct
* Private IP Connectivity Successful

### Screenshot

<img width="1305" height="700" alt="image" src="https://github.com/user-attachments/assets/1852d52f-378b-4374-a5b8-91ebd518a15b" />


---

## Project Outcome

Successfully implemented and validated a secure Azure networking environment using:

* Virtual Networks
* Subnets
* Network Security Groups
* Virtual Machines
* Private IP Communication

---

## Key Learning Outcomes

* Azure Networking Fundamentals
* CIDR and Address Spaces
* Virtual Network Design
* Network Segmentation
* NSG Configuration
* Private vs Public IP Concepts
* Connectivity Troubleshooting
* Azure Infrastructure Administration

---
