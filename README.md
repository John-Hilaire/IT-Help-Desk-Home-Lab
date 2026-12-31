# IT Help Desk & Active Directory Home Lab

## About Me

My name is John Hilaire. I am an IT student at College of DuPage and currently work as an HVAC Technician at Green Air Care.

I am transitioning into IT Support and Cybersecurity while preparing for my CompTIA A+ certification.

My professional background in HVAC has helped me develop technical troubleshooting, customer service, independent problem-solving, and system diagnostic skills that are transferable to the IT industry.

This portfolio documents my hands-on IT training, technical projects, troubleshooting experience, and professional development.

## Project Overview

This home lab simulates a small business IT environment using Windows Server, Active Directory, and domain-joined Windows 11 workstations.

The project focuses on practical IT support, system administration, network troubleshooting, identity and access management, and security configuration.

## Project Objectives

- Develop practical IT help desk skills.
- Learn Windows Server and Active Directory administration.
- Practice network configuration and troubleshooting.
- Manage domain users, computers, and security groups.
- Implement group-based access controls.
- Configure centralized security policies.
- Simulate real-world IT support incidents.
- Develop professional technical documentation skills.
- Build a foundation for a career in cybersecurity.

## Lab Environment

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtualization |
| Windows Server 2025 | Domain controller and server administration |
| Windows 11 Pro | Client workstations |
| Active Directory Domain Services | Identity and access management |
| DNS | Domain name resolution |
| Group Policy | Centralized configuration and security |
| SMB and NTFS | File sharing and access control |
| Windows Defender Firewall | Network security |
| PowerShell | System administration and diagnostics |
| Command Prompt | Network and authentication troubleshooting |
| ServiceNow | Planned help desk ticketing practice |

## Network Configuration

| Device | Operating System | IP Address |
|---|---|---|
| SERVER2025-PC | Windows Server 2025 | 192.168.1.10 |
| GOJO | Windows 11 Pro | 192.168.1.11 |
| NARUTO | Windows 11 Pro | 192.168.1.12 |

- Domain: mydomain.com
- Network: 192.168.1.0/24
- Virtual network: ADNETWORK
- Network type: Isolated VirtualBox internal network

## Network Topology

```text
           SERVER2025-PC
           Windows Server 2025
           Active Directory / DNS
           192.168.1.10
                  |
        ADNETWORK Internal Network
                  |
         +--------+--------+
         |                 |
        GOJO             NARUTO
    Windows 11 Pro    Windows 11 Pro
    192.168.1.11      192.168.1.12
```

## Completed Projects

| Lab | Project | Status |
|---|---|---|
| 01 | [VirtualBox and Network Configuration](01-Lab-Environment/) | Completed |
| 02 | [Active Directory and DNS](02-Active-Directory-and-DNS/) | Completed |
| 03 | [Windows Domain Joining](03-Windows-Domain-Joining/) | Completed |
| 04 | [Employee Accounts and Security Groups](04-Employee-Accounts-and-Security-Groups/) | Completed |
| 05 | [Domain Authentication Troubleshooting](05-Domain-Authentication-Troubleshooting/) | Completed |
| 06 | [Password Resets and Help Desk](06-Password-Resets-and-Help-Desk/) | Completed |
| 07 | [Account Lockout and Recovery](07-Account-Lockout-and-Recovery/) | Completed |
| 08 | [Shared Folders and NTFS Permissions](08-Shared-Folders-and-NTFS-Permissions/) | Completed |
| 09 | [Group Policy Management](09-Group-Policy-Management/) | Completed |
| 10 | ServiceNow and Help Desk Ticketing | Pending |

## Simulated Help Desk Incidents

| Incident | Issue | Resolution | Status |
|---|---|---|---|
| INC0000001 | Forgotten domain password | Password reset and successful authentication | Resolved |
| INC0000002 | Locked domain account | Account unlocked and login restored | Resolved |
| INC0000003 | Departmental shared folder access | SMB and NTFS permissions corrected | Resolved |

These incidents were simulated and documented as part of hands-on IT help desk training.

## Technical Skills Demonstrated

### Active Directory and Windows Administration

- Domain controller administration
- Domain-joined workstation configuration
- Organizational unit management
- Employee account creation
- Security group management
- Password resets
- Account lockout and recovery
- Group Policy configuration

### Networking and Troubleshooting

- TCP/IP configuration
- Static IP addressing
- DNS configuration and verification
- Network connectivity testing
- Domain authentication troubleshooting
- SMB connectivity testing
- Network profile troubleshooting

### Security and Access Management

- Group-based access control
- SMB share permissions
- NTFS permissions
- Permission inheritance
- Principle of least privilege
- Authorized and unauthorized access testing
- Centralized Windows Firewall configuration

### IT Help Desk and Technical Documentation

- Incident identification
- Systematic troubleshooting
- Root cause investigation
- User account recovery
- Resolution verification
- Simulated help desk ticket documentation
- Technical project documentation

## Troubleshooting Experience

Throughout this project, I investigated and resolved several technical issues, including:

- Virtual machine performance limitations
- Workstation connectivity failures
- Domain authentication and security group membership issues
- Forgotten passwords and locked user accounts
- Missing SMB network shares
- Incorrect file sharing permissions
- Windows Firewall and network profile issues

Each lab documents the diagnostic process, corrective actions, verification results, and lessons learned.

## Certification and Professional Development

- CompTIA A+ — In Progress
- Information Technology — College of DuPage
- Active Directory and Windows Server home lab training
- Networking and cybersecurity fundamentals

## Project Status

Nine of ten planned practical labs have been completed.

ServiceNow training remains pending until access to a developer instance becomes available.

This portfolio will continue to expand as I develop additional IT support, networking, system administration, and cybersecurity skills.

## Disclaimer

All projects were performed in an isolated virtual home lab for educational and professional development purposes.

Employee accounts and help desk incidents are simulated. No production systems or actual employee information were involved.

The technical skills demonstrated reflect hands-on lab experience rather than production IT employment.
