# IT Help Desk & Active Directory Home Lab

## About Me

My name is John Hilaire. I am an IT student at College of DuPage and currently work as an HVAC Technician at Green Air Care.

I am transitioning into IT Support and Cybersecurity while preparing for my CompTIA A+ certification.

My professional background in HVAC has helped me develop technical troubleshooting, customer service, independent problem-solving, and system diagnostic skills that are transferable to the IT industry.

This portfolio documents my hands-on IT training, technical projects, troubleshooting experience, and professional development.

## Project Objectives

- Develop practical IT help desk skills.
- Learn Windows Server and Active Directory administration.
- Practice network configuration and troubleshooting.
- Manage domain users, computers, and security groups.
- Simulate real-world IT support incidents.
- Develop professional technical documentation skills.
- Build a foundation for a career in cybersecurity.

## Lab Environment

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtualization |
| Windows Server 2025 | Domain Controller |
| Active Directory | Identity and Access Management |
| DNS | Name Resolution |
| Windows 11 Pro | Client Workstations |
| Command Prompt | Troubleshooting and Verification |
| Task Manager | System Performance Monitoring |
| ServiceNow | Planned IT Service Management Training |

## Network Architecture

    Windows Server 2025
    Active Directory / DNS
    192.168.1.10
            |
        ADNETWORK
        /       \
      GOJO     NARUTO
    Windows 11  Windows 11
    192.168.1.11

All virtual machines are connected to an isolated VirtualBox internal network.

## Virtual Machine Configuration

| Device | Operating System | RAM | vCPUs |
|---|---|---|---|
| Domain Controller | Windows Server 2025 | 9.79 GB | 6 |
| GOJO | Windows 11 Pro | 8 GB | 4 |
| NARUTO | Windows 11 Pro | 8 GB | 4 |

## Project Portfolio

Click any completed project below to view its technical documentation, implementation procedures, troubleshooting steps, verification results, and lessons learned.

| Project | Status |
|---|---|
| [Lab 01 - VirtualBox and Network Configuration](01-Lab-Environment/README.md) | Core tasks completed |
| [Lab 02 - Active Directory and DNS](02-Active-Directory-and-DNS/README.md) | Core tasks completed |
| [Lab 03 - Windows 11 Domain Joining](03-Windows-Domain-Joining/README.md) | GOJO verified |
| [Lab 04 - Employee Accounts and Security Groups](04-Employee-Accounts-and-Security-Groups/README.md) | Completed |
| [Lab 05 - Domain Authentication Troubleshooting](05-Domain-Authentication-Troubleshooting/README.md) | Completed |
| [Lab 06 - Password Resets and Help Desk Tickets](06-Password-Resets-and-Help-Desk/README.md) | Completed |
| Lab 07 - Account Lockout and Recovery | In Progress |
| Lab 08 - Shared Folder Permissions | Planned |
| Lab 09 - Group Policy Management | Planned |
| Lab 10 - ServiceNow Ticket Management | Awaiting Instance Availability |

## Technical Skills

### Active Directory Administration

- Domain controller verification
- Organizational unit management
- User account administration
- Security group management
- Domain authentication
- Administrative password resets
- Security access token verification

### Networking

- IPv4 addressing
- Subnetting fundamentals
- DNS configuration and verification
- DNS SRV records
- Network connectivity troubleshooting
- Internal virtual network configuration

### Windows Administration

- Windows Server 2025
- Windows 11 Pro
- Domain membership verification
- Local and domain account management
- Windows command-line diagnostics

### Virtualization

- VirtualBox configuration
- Virtual machine resource allocation
- CPU and memory management
- Performance troubleshooting
- Host resource monitoring

### IT Help Desk Operations

- Employee onboarding
- Account recovery
- Simulated incident management
- Systematic troubleshooting
- Root cause investigation
- Resolution verification
- Technical documentation

## Command-Line Experience

| Command | Purpose |
|---|---|
| ipconfig /all | Display network configuration |
| ping | Test network connectivity |
| nslookup | Verify DNS resolution |
| hostname | Identify the current computer |
| whoami | Identify the authenticated user |
| whoami /groups | Inspect security token group memberships |
| net user /domain | Retrieve domain account information |
| netdom query dc | Identify domain controllers |
| systeminfo | Retrieve system and domain information |

## Troubleshooting Experience

### Virtual Machine Performance

Investigated slow virtual machine performance and frequent freezing. Adjusted CPU and memory allocations and observed improved responsiveness while operating all three virtual machines simultaneously.

### Active Directory Security Group Membership

Investigated missing security group membership by comparing Active Directory account information with the user's current security access token.

Corrected group membership and verified successful authentication with the expected security group.

### Employee Password Recovery

Performed an administrative password reset, required a password change at the next logon, and verified successful employee authentication.

Documented the resolution using a simulated help desk incident.

## Professional Development

| Category | Details |
|---|---|
| Education | College of DuPage - IT Student |
| Current Employment | HVAC Technician at Green Air Care |
| Certification | CompTIA A+ - In Progress |
| Career Transition | Information Technology |
| Career Interests | IT Support, System Administration, and Cybersecurity |

## Future Learning Objectives

- Active Directory account lockout recovery
- NTFS and shared folder permissions
- Group Policy administration
- ServiceNow incident management
- PowerShell administration
- Windows event log analysis
- Cybersecurity fundamentals

## Outstanding Lab Investigations

- Determine the cause of the initial DNS lookup timeout warning.
- Complete secondary workstation network and authentication verification.
- Continue monitoring virtual machine performance.

## Contact

Connect with me on LinkedIn using the link on my GitHub profile.

## Disclaimer

All projects are performed in an isolated personal home lab using fictional employee accounts and simulated business scenarios.

This portfolio represents hands-on technical learning and professional development, not production enterprise administration.

The portfolio will continue to be updated as additional projects are completed.
