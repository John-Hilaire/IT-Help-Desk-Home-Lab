# Lab 03 — Windows 11 Domain Joining

## Objective

Verify that a Windows 11 workstation is connected to an Active Directory domain and can communicate with the domain controller for centralized authentication and management.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS
- TCP/IP
- Oracle VirtualBox
- Windows Command Prompt

## Lab Environment

| Configuration | Value |
|---|---|
| Domain | mydomain.com |
| Domain Controller | SERVER2025-PC |
| Domain Controller IP | 192.168.1.10 |
| Client Workstation | GOJO |
| Client IP Address | 192.168.1.11 |
| Client DNS Server | 192.168.1.10 |
| Subnet Mask | 255.255.255.0 |
| Virtual Network | ADNETWORK |
| Client RAM | 8 GB |
| Client vCPUs | 4 |

## Domain Joining Prerequisites

- Windows edition that supports Active Directory domain joining.
- Network connectivity to the domain controller.
- Correct DNS server configuration.
- Valid domain credentials with appropriate permissions.
- Accessible Active Directory domain services.

## Implementation and Verification

1. Verified the workstation's network adapter configuration.
2. Configured the workstation to use the internal DNS server.
3. Tested connectivity to the domain controller.
4. Verified internal domain name resolution.
5. Confirmed the workstation's domain membership.
6. Verified the computer account in Active Directory.
7. Tested authentication using a domain employee account.

## Verification Commands

### Verify workstation hostname

    hostname

Result: GOJO

### Verify network connectivity

    ping 192.168.1.10

Result: Successful communication with 0% packet loss.

### Verify DNS resolution

    nslookup mydomain.com

Result: Successfully resolved the internal domain name, with an initial timeout warning.

### Verify domain membership

    systeminfo | findstr /B /C:"Domain"

Result: mydomain.com

### Verify current user identity

    whoami

Initial result: gojo\john

Domain login result: mydomain\mcarter

## Local Accounts vs. Domain Accounts

| Feature | Local Account | Domain Account |
|---|---|---|
| Account management | Individual computer | Active Directory |
| Authentication | Local computer | Domain-based authentication |
| Centralized administration | No | Yes |
| Example | gojo\john | mydomain\mcarter |

## Troubleshooting and Investigation

### Problem

The workstation was confirmed to be a member of the Active Directory domain, but the initial user session was running under a local account.

### Investigation

- Verified the workstation hostname.
- Confirmed domain membership using systeminfo.
- Used whoami to identify the current user.
- Distinguished between local and domain account credentials.
- Tested authentication using a domain employee account.

### Resolution

Successfully signed into GOJO using the domain account mcarter@mydomain.com.

The whoami command confirmed the authenticated identity as mydomain\mcarter.

## Verification Results

| Test | Status |
|---|---|
| Workstation hostname | Passed |
| Domain controller connectivity | Passed |
| Internal DNS resolution | Passed with warning |
| GOJO domain membership | Passed |
| GOJO computer account in Active Directory | Passed |
| Local account identification | Passed |
| Domain account authentication | Passed |
| Secondary workstation verification | Pending |

## Skills Demonstrated

- Windows workstation administration
- Active Directory domain membership verification
- Client DNS configuration
- Network connectivity troubleshooting
- Local and domain account management
- Domain authentication
- Windows command-line troubleshooting
- Technical documentation

## Lessons Learned

A domain-joined computer can still use local user accounts.

Domain membership and domain user authentication are separate concepts.

Correct DNS configuration is essential for locating Active Directory domain services.

The whoami command helps identify the security identity associated with the current user session.

## Lab Status

GOJO domain membership and domain account authentication have been successfully verified.

NARUTO has a computer account in Active Directory, but its network configuration and domain authentication require further verification.

## Disclaimer

All activities were performed in an isolated personal home lab for educational and professional development purposes.
