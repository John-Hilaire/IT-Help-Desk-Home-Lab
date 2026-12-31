# Lab 07 — Account Lockout and Recovery

## Objective

Configure an Active Directory account lockout policy, simulate a locked user account, and restore access using standard IT help desk procedures.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services
- Active Directory Users and Computers
- Group Policy Management
- Command Prompt
- Oracle VirtualBox

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | mydomain.com |
| Domain Controller | SERVER2025-PC |
| Workstation | GOJO |
| Test User | Michael Carter (mcarter) |

## Account Lockout Policy

| Policy | Setting |
|---|---|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 10 minutes |
| Reset account lockout counter after | 10 minutes |

The Default Domain Policy was modified to enforce account lockout restrictions.

Administrator account lockout was disabled as a precaution specific to this isolated training environment.

## Implementation

1. Reviewed the existing domain account policy.
2. Configured account lockout settings using Group Policy Management.
3. Applied and verified the updated policy.
4. Simulated repeated incorrect password attempts.
5. Confirmed that the test account was locked.
6. Located the affected user in Active Directory Users and Computers.
7. Unlocked the account without resetting the password.
8. Verified successful domain authentication.

## Commands Used

```cmd
net accounts /domain
gpupdate /force
hostname
whoami
```

## Simulated Help Desk Incident

| Field | Details |
|---|---|
| Incident Number | INC0000002 |
| Caller | Michael Carter |
| Department | IT |
| Workstation | GOJO |
| Priority | P4 - Low |
| Category | Account Access |
| Status | Resolved |

### Issue

The employee was unable to sign in to the domain account.

### Root Cause

Repeated incorrect password attempts triggered the configured account lockout policy.

### Resolution

- Simulated verification of the employee's identity.
- Confirmed the account lockout in Active Directory.
- Unlocked the affected account.
- Verified successful authentication using the existing password.

A password reset was not required.

## Verification Results

| Test | Result |
|---|---|
| Account lockout policy configured | Passed |
| Account lockout triggered | Passed |
| Locked account identified | Passed |
| Account successfully unlocked | Passed |
| Domain login restored | Passed |

## Screenshot Evidence

- `02-account-lockout-policy-after.png`
- `03-locked-user-account.png`
- `05-account-recovery-verification.png`

## Skills Demonstrated

- Active Directory account administration
- Group Policy configuration
- Account lockout troubleshooting
- Authentication recovery
- Identity and access management
- Help desk incident documentation

## Lessons Learned

Account lockout policies help protect domain accounts against repeated password attempts.

Recurring account lockouts may require investigation of outdated saved credentials, background services, or repeated authentication failures.

Windows Security Event ID 4740 can assist with investigating account lockouts.

## Lab Status

Completed — configuration, troubleshooting, and account recovery verified.

## Disclaimer

This project was performed in an isolated virtual home lab using simulated employee accounts and help desk incidents. No production systems or actual employee information were involved.
