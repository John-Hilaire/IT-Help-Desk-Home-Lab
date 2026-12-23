# Lab 02 — Active Directory and DNS

## Objective

Verify and administer a Windows Server 2025 domain controller that provides centralized authentication, directory services, and DNS resolution for a simulated business environment.

## Technologies Used

- Windows Server 2025
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Active Directory Users and Computers (ADUC)
- Windows Server Manager
- Windows Command Prompt
- Oracle VirtualBox

## Domain Controller Configuration

| Configuration | Value |
|---|---|
| Operating System | Windows Server 2025 |
| Hostname | SERVER2025-PC |
| Domain | mydomain.com |
| IPv4 Address | 192.168.1.10 |
| Subnet Mask | 255.255.255.0 |
| RAM | 9.79 GB |
| vCPUs | 6 |
| Virtual Network | ADNETWORK |
| Directory Service | Active Directory Domain Services |
| DNS | Local DNS Server |

## Implementation and Verification

1. Verified the domain controller's static IPv4 configuration.
2. Verified the Active Directory domain.
3. Tested internal DNS name resolution.
4. Queried Active Directory DNS service records.
5. Accessed Active Directory Users and Computers.
6. Examined organizational units and built-in containers.
7. Verified registered domain computer accounts.

## Verification Commands

### Identify the domain controller

    netdom query dc

Result: Successfully identified SERVER2025-PC as the domain controller.

### Verify internal DNS resolution

    nslookup mydomain.com

Result: The domain resolved to 192.168.1.10.

### Query the DNS server directly

    nslookup mydomain.com 192.168.1.10

Result: The internal DNS server successfully resolved the domain name.

### Verify Active Directory LDAP service records

    nslookup -type=SRV _ldap._tcp.dc._msdcs.mydomain.com 192.168.1.10

## DNS SRV Record Results

| Record | Value |
|---|---|
| Service | LDAP |
| Protocol | TCP |
| Priority | 0 |
| Weight | 100 |
| Port | 389 |
| Target | server2025-pc.mydomain.com |
| IP Address | 192.168.1.10 |

The SRV record successfully identified the domain controller and its LDAP service endpoint.

## Active Directory Structure

Examined the following organizational units and containers:

- Builtin
- Computers
- Departments
- Domain Controllers
- Employees
- ForeignSecurityPrincipals
- Managed Service Accounts
- Users

## Organizational Units and Containers

| Component | Purpose |
|---|---|
| Employees | Organize employee directory objects |
| Departments | Organize departmental directory objects |
| Computers | Default container for computer accounts |
| Domain Controllers | Organize domain controller accounts |
| Users | Default container for various user and group accounts |
| Builtin | Contains built-in security groups |
| ForeignSecurityPrincipals | Represents security principals from external trusted domains |
| Managed Service Accounts | Contains managed service accounts |

## Troubleshooting

### Problem

DNS queries displayed an initial timeout warning and identified the DNS server as Unknown, despite successfully resolving the requested records.

### Investigation

- Queried the domain name using the default DNS configuration.
- Queried the domain controller's DNS server directly.
- Verified the LDAP SRV record.
- Confirmed network connectivity between the workstation and domain controller.

### Results

The domain controller successfully returned the requested DNS records.

A reverse DNS lookup issue is a possible explanation for the server identification warning, but the root cause has not been confirmed.

Further DNS investigation is required.

## Verification Results

| Test | Status |
|---|---|
| Domain controller identification | Passed |
| Internal domain name resolution | Passed with warning |
| Direct DNS server query | Passed with warning |
| LDAP SRV record verification | Passed |
| Active Directory management console | Passed |
| Organizational unit inspection | Passed |
| DNS timeout root cause | Pending |

## Skills Demonstrated

- Windows Server administration
- Active Directory administration fundamentals
- Domain controller verification
- DNS configuration verification
- DNS troubleshooting
- LDAP service record verification
- Organizational unit management
- Windows command-line troubleshooting
- Technical documentation

## Lessons Learned

Active Directory relies on DNS to locate domain controllers and directory services.

DNS SRV records identify the servers and ports associated with specific network services.

Successful network connectivity does not automatically guarantee that DNS and authentication services are functioning correctly.

Organizational units help administrators organize directory objects, delegate administrative responsibilities, and apply Group Policy.

Troubleshooting requires verifying results rather than assuming that a successful response means every component is functioning correctly.

## Lab Status

Core Active Directory and DNS services have been successfully verified.

The initial DNS timeout warning remains under investigation.

## Disclaimer

All activities were performed in an isolated personal home lab for educational and professional development purposes.
