# Home Lab Setup

## Overview
This project demonstrates the setup of a segmented virtual lab designed to simulate a small enterprise enviroment. It will serve as the foundation for future cybersecurity labs. The lab was built using VirtualBox and it includes multiple virtual machines configured for isolation, controlled connectivity, and future security testing.

## Objective
To design and implement a segmented virtualized network lab that simulates a small enterprise environment using Active Directory. This phase focuses on building and configuring the core infrastructure, including virtual machines, network segmentation, and controlled internet access for designated hosts (Windows Server 2025 domain controller and Kali Linux system), while isolating client and vulnerable systems within a private network.

### Skills Learned
- Virtual machine provisioning and lifecycle management
- Resource allocation and performance optimization in constrained environments
- Network segmentation using NAT and host-only adapters
- Private IP addressing and subnet configuration
- Lab isolation for safe cybersecurity testing
- Basic network validation and troubleshooting

### Tools Used
- Oracle VirtualBox (v7.2.12)
- Windows Server 2025 (Domain Controller preparation)
- Windows 10 (client system)
- Kali Linux (attacker system)
- Metasploitable 2 (vulnerable target)
- Ubuntu Server (internal service simulation)
- Networking: NAT, Host-only adapters

## Steps
<div>
1. ISO Acquisition
I began by downloading ISO images for all required virtual machines:
  
- Kali Linux (latest release)
- Windows 10
- Windows Server 2025
- Metasploitable 2
- Ubuntu Server (LTS version)

All ISOs were stored in a centralized directory for efficient access during the creation of my VMs.
</div>
<div>
2. Virtual Machine Creation
  
Using Oracle VirtualBox, I created virtual machines for each ISO I downloaded, and configured them based on available system resources.
</div>
<div>
3. Resource Allocation

Due to hardware constraints (16GB RAM, 8 cores), each VM was optimized:

|VM	                 |RAM 	                  |CPU	               |Storage    |
|--------------------|------------------------|--------------------|-----------|
|Metasploitable 2    |512 MB	                |1 core	             |8 GB       |
|Ubuntu Server	     |1 GB	                  |1 core	             |15 GB      |
|Kali Linux	         |3 GB	                  |2 cores	           |30 GB      |
|Windows 10	         |3 GB	                  |2 cores	           |40 GB      |
|Windows Server 2025 |4 GB	                  |2 cores	           |50 GB      |
</div>
<div>
4. Network Segmentation Design

To simulate a secure and isolated lab environment:

Host-Only Network (192.168.56.0/24):
- Windows 10
- Ubuntu Server LTS
- Metasploitable 2

Internal communication only (no internet access)

Dual-Homed Systems:
- Kali Linux
- Windows Server 2025

Connected to:
- Host-only network (internal access)
- NAT (internet access for updates/tools)

This design ensures controlled interaction while maintaining isolation from external networks.
</div>
<div>
5. Network Configuration

Each VM was assigned a static IP address within:

- Subnet: 192.168.56.0/24
- Gateway: 192.168.56.1

This ensures consistent communication across the lab environment.

<img width="900" height="738" alt="Screenshot 2026-06-29 004055" src="https://github.com/user-attachments/assets/b3088152-adb8-45f1-b222-d9e7670a9ded" />

Figure 1: Home lab network topology.
</div>
<div>
6. Validation & Testing

After completing setup:

- Created a snapshot of the Windows Server 2025 VM to preserve a clean baseline
- Verified connectivity between systems using ICMP (ping)
- From Kali Linux, tested communication using:
 ping -c 4 <target IP>

Successfully confirmed connectivity to:
- Metasploitable 2
- Ubuntu Server

<img width="1920" height="1020" alt="Screenshot 2026-07-08 232511" src="https://github.com/user-attachments/assets/aa5b20a3-8ce4-4881-b92e-f40b0dbc8aac" />

Figure 2: Ping attempts from the Kali Linux VM.
</div>

## Next Steps

- Configure Active Directory Domain Services (AD DS)
- Join Windows 10 client to the domain
- Create users and apply Group Policies
- Begin offensive security testing using Kali Linux
- Analyze authentication and system logs
