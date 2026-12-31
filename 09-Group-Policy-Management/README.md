# Lab 09 — Group Policy Management

## Objective

Configure and deploy a centralized Windows Firewall policy using Active Directory Group Policy, verify policy application, and troubleshoot workstation network connectivity.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services
- Group Policy Management
- Windows Defender Firewall
- PowerShell
- Command Prompt
- Oracle VirtualBox

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | mydomain.com |
| Domain Controller | SERVER2025-PC |
| Server IP Address | 192.168.1.10 |
| Workstation 1 | GOJO - 192.168.1.11 |
| Workstation 2 | NARUTO - 192.168.1.12 |
| Network | 192.168.1.0/24 |
| Organizational Unit | Workstations |

## Group Policy Configuration

Created a dedicated Group Policy Object named:

**Workstation Firewall - Allow ICMPv4**

The GPO was linked to the Workstations organizational unit containing the GOJO computer account.

### Firewall Rule

| Setting | Configuration |
|---|---|
| Rule Name | Allow ICMPv4 Echo Request - Lab Subnet |
| Direction | Inbound |
| Protocol | ICMPv4 |
| ICMP Type | Echo Request |
| Action | Allow |
| Network Profile | Domain |
| Remote IP Scope | 192.168.1.0/24 |
| Enabled | Yes |

The rule was restricted to the internal lab subnet and Domain network profile to avoid unnecessarily broad firewall access.

## Implementation

1. Investigated unsuccessful workstation-to-workstation connectivity.
2. Created a Workstations organizational unit.
3. Moved the GOJO computer account into the Workstations OU.
4. Created and linked a dedicated Group Policy Object.
5. Configured a restricted inbound ICMPv4 firewall rule.
6. Refreshed Group Policy on the client workstation.
7. Verified the firewall rule in the active policy store.
8. Tested workstation-to-workstation connectivity.
9. Investigated a subsequent network profile issue.
10. Restored and verified successful connectivity.

## Commands Used

### Group Policy Refresh

```cmd
gpupdate /force
```

### Connectivity Testing

```cmd
ping 192.168.1.11
ping 192.168.1.12
```

### Domain Controller Discovery

```cmd
nltest /dsgetdc:mydomain.com /force
```

### Secure Channel Status

```cmd
nltest /sc_query:mydomain.com
```

### Network Profile Verification

```powershell
Get-NetConnectionProfile
```

### LDAP Connectivity Testing

```powershell
Test-NetConnection 192.168.1.10 -Port 389
```

### Firewall Policy Verification

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName "Allow ICMPv4 Echo Request - Lab Subnet" | Format-List DisplayName,Enabled,Profile,Direction,Action,PolicyStoreSource,PolicyStoreSourceType
```

## Troubleshooting

### Issue 1 — Workstation Connectivity Failure

Both workstations could communicate with the domain controller, but workstation-to-workstation ping requests were unsuccessful.

Windows Firewall configuration was investigated.

### Resolution

Configured a restricted local ICMPv4 firewall rule on NARUTO and deployed a centralized firewall rule to GOJO through Group Policy.

Successful bidirectional connectivity was subsequently verified.

### Issue 2 — Incorrect Network Profile

GOJO later identified its network connection as Public rather than DomainAuthenticated.

The deployed firewall rule was restricted to the Domain profile and therefore did not apply to the active Public network profile.

### Diagnostic Steps

- Verified domain controller discovery.
- Tested LDAP connectivity over TCP port 389.
- Queried the domain secure channel status.
- Inspected the active network profile.
- Verified the deployed firewall rule.

### Resolution

Restarted GOJO while the domain controller remained operational.

The network profile returned to DomainAuthenticated, and successful connectivity was restored.

The underlying cause of the unexpected Public network profile was not conclusively established.

## Verification Results

| Test | Result |
|---|---|
| Group Policy Object created | Passed |
| GPO linked to Workstations OU | Passed |
| Group Policy refresh | Passed |
| Firewall rule present in active policy store | Passed |
| Firewall policy source type | GroupPolicy |
| LDAP connectivity | Passed |
| Domain network profile restored | Passed |
| Workstation connectivity | Passed |

## Screenshot Evidence

- `02-gpo-inbound-firewall-rule.png`
- `06-gpo-firewall-deployment-verification.png`
- `08-gpo-connectivity-verification.png`

## Skills Demonstrated

- Group Policy administration
- Organizational unit management
- Centralized Windows Firewall configuration
- Network connectivity troubleshooting
- PowerShell diagnostics
- Domain authentication troubleshooting
- Network profile management
- Principle of least privilege

## Lessons Learned

Group Policy allows administrators to centrally manage security configurations across domain-joined computers.

A successfully deployed firewall rule may not apply if its configured network profile does not match the workstation's active network profile.

Troubleshooting should include verifying connectivity, policy deployment, domain authentication, and network profile configuration before making unnecessary security changes.

## Lab Status

Completed — Group Policy deployment, firewall configuration, and workstation connectivity successfully verified.

## Disclaimer

This project was performed in an isolated virtual home lab. No production systems or actual employee information were involved.
