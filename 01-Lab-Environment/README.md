# Lab 01 — VirtualBox and Network Configuration

## Objective

Build an isolated virtual network to simulate a small business IT environment for Active Directory administration and help desk training.

## Technologies Used

- Oracle VirtualBox
- Windows Server 2025
- Windows 11 Pro
- TCP/IP
- DNS
- Windows Command Prompt

## Virtual Machine Configuration

| Device | Operating System | RAM | vCPUs |
|---|---|---|---|
| Domain Controller | Windows Server 2025 | 8 GB | 4 |
| GOJO | Windows 11 Pro | 6 GB target | 2 target |
| NARUTO | Windows 11 Pro | 6 GB target | 2 target |

## Network Configuration

Network type: VirtualBox Internal Network

Network name: ADNETWORK

Subnet: 192.168.1.0/24

| Device | IP Address | DNS Server |
|---|---|---|
| Domain Controller | 192.168.1.10 | Local DNS |
| GOJO | 192.168.1.11 | 192.168.1.10 |
| NARUTO | Pending verification | Pending verification |

## Implementation

1. Configured virtual machine network adapters.
2. Connected the Windows virtual machines to ADNETWORK.
3. Assigned static IPv4 addresses to the server and GOJO.
4. Configured GOJO to use the domain controller for DNS.
5. Tested network connectivity and domain name resolution.

## Verification Commands

### Verify IP configuration

    ipconfig /all

### Test server connectivity

    ping 192.168.1.10

### Test DNS resolution

    nslookup mydomain.com

### Verify workstation hostname

    hostname

## Results

- Successfully established communication between GOJO and the domain controller.
- Ping test returned 0% packet loss.
- Successfully resolved the internal domain name.
- DNS lookup returned an initial timeout warning that requires further investigation.

## Skills Demonstrated

- Virtual machine configuration
- IPv4 addressing
- Internal network configuration
- DNS configuration
- Network connectivity testing
- Command-line troubleshooting

## Lessons Learned

A domain controller should have a consistent IP address so client computers can reliably locate domain services.

Domain-joined workstations should use DNS servers that can resolve Active Directory service records.

## Lab Status

Core network connectivity established. Secondary workstation verification and DNS warning investigation remain pending.
