# Lab 01 — VirtualBox and Network Configuration

## Objective

Build an isolated virtual network to simulate a small business IT environment for Active Directory administration, network troubleshooting, and IT help desk training.

## Technologies Used

- Oracle VirtualBox
- Windows Server 2025
- Windows 11 Pro
- TCP/IP
- DNS
- Windows Command Prompt
- Windows Task Manager

## Host Computer Specifications

| Component | Specification |
|---|---|
| Processor | Intel Core i5-12500H |
| Physical Cores | 12 |
| Logical Processors | 16 |
| RAM | 32 GB |
| Storage | NVMe SSD |
| Operating System | Windows 11 |
| Virtualization Platform | Oracle VirtualBox |

## Virtual Machine Configuration

| Device | Operating System | RAM | vCPUs |
|---|---|---|---|
| Domain Controller | Windows Server 2025 | 9.79 GB | 6 |
| GOJO | Windows 11 Pro | 8 GB | 4 |
| NARUTO | Windows 11 Pro | 8 GB | 4 |
| **Total Allocated** | | **25.79 GB** | **14** |

## Network Configuration

- Network Type: VirtualBox Internal Network
- Network Name: ADNETWORK
- Subnet: 192.168.1.0/24
- Domain: mydomain.com
- Subnet Mask: 255.255.255.0

| Device | IP Address | DNS Server |
|---|---|---|
| Domain Controller | 192.168.1.10 | Local DNS |
| GOJO | 192.168.1.11 | 192.168.1.10 |
| NARUTO | Pending verification | Pending verification |

## Network Topology

    Windows Server 2025
    Active Directory / DNS
    192.168.1.10
            |
        ADNETWORK
        /       \
      GOJO     NARUTO
    Windows 11  Windows 11
    192.168.1.11

## Implementation

1. Configured the virtual machine network adapters.
2. Connected all three Windows virtual machines to ADNETWORK.
3. Assigned static IPv4 addresses to the domain controller and GOJO.
4. Configured GOJO to use the domain controller for DNS.
5. Tested network connectivity.
6. Verified internal domain name resolution.
7. Monitored virtual machine performance.
8. Adjusted CPU and memory allocations to improve responsiveness.

## Verification Commands

### Verify IP configuration

    ipconfig /all

Displays network adapter settings, IP addresses, subnet masks, and DNS server information.

### Test server connectivity

    ping 192.168.1.10

Verifies network communication between the workstation and domain controller.

### Test DNS resolution

    nslookup mydomain.com

Verifies whether DNS can resolve the internal domain name.

### Verify workstation hostname

    hostname

Displays the name of the current computer.

## Performance Troubleshooting and Optimization

### Problem

During initial lab testing, the virtual machines experienced slow performance, delayed responses, and frequent freezing.

These performance issues interrupted Active Directory administration and reduced lab productivity.

### Troubleshooting Performed

- Monitored host CPU, memory, and disk utilization using Task Manager.
- Reviewed virtual machine hardware configurations.
- Investigated hardware virtualization settings.
- Reviewed VirtualBox performance settings.
- Adjusted CPU and memory allocations.
- Tested performance while running all three virtual machines simultaneously.

### Resource Allocation Changes

| Virtual Machine | Previous RAM | Updated RAM | Previous vCPUs | Updated vCPUs |
|---|---|---|---|---|
| Domain Controller | 8 GB | 9.79 GB | 4 | 6 |
| GOJO | 6 GB target | 8 GB | 2 target | 4 |
| NARUTO | 6 GB target | 8 GB | 2 target | 4 |

### Observed Results

Following the configuration changes, I observed:

- Improved virtual machine responsiveness.
- Reduced freezing and delays.
- Improved performance while running all three virtual machines simultaneously.
- Smoother Active Directory lab operations.

These results are based on practical observations rather than formal performance benchmarks.

### Ongoing Monitoring

The virtual machines collectively have approximately 25.79 GB of RAM allocated, leaving approximately 6.21 GB for the host operating system before virtualization overhead.

Host CPU and memory utilization will continue to be monitored to prevent resource contention and maintain system stability.

## Network Verification Results

| Test | Result |
|---|---|
| Domain controller IP configuration | Successful |
| GOJO IP configuration | Successful |
| GOJO-to-server connectivity | Successful |
| Ping packet loss | 0% |
| Internal domain name resolution | Successful with initial timeout warning |
| Simultaneous operation of all three VMs | Successful |
| Virtual machine responsiveness | Improved |
| NARUTO network verification | Pending |

## Outstanding Issues

- Investigate the initial DNS lookup timeout warning.
- Verify NARUTO's IP configuration and network connectivity.
- Continue monitoring host resource utilization.

## Skills Demonstrated

- Virtual machine configuration
- Virtualization resource management
- IPv4 addressing and subnetting fundamentals
- Internal network configuration
- DNS configuration
- Network connectivity testing
- Windows command-line troubleshooting
- System performance monitoring
- CPU and memory allocation
- Technical documentation
- Systematic problem-solving

## Lessons Learned

A domain controller should have a consistent IP address so client computers can reliably locate domain services.

Domain-joined workstations should use DNS servers capable of resolving Active Directory service records.

Virtual machine performance depends on balancing available host resources with guest operating system requirements.

Troubleshooting should involve identifying the problem, investigating potential causes, implementing changes, and verifying the results.

Technical documentation should accurately distinguish verified results from unresolved issues.

## Lab Status

Core virtual network configuration and connectivity testing have been completed.

Virtual machine performance has improved following CPU and memory allocation adjustments.

Secondary workstation verification, DNS timeout investigation, and ongoing performance monitoring remain pending.

## Disclaimer

All configurations and troubleshooting activities were performed in an isolated personal home lab for educational and professional development purposes.
