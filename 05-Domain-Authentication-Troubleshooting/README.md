# Lab 05 — Domain Authentication Troubleshooting

## Objective

Investigate and resolve a security group membership issue affecting a domain employee account in a simulated enterprise environment.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Windows Command Prompt
- Oracle VirtualBox

## Simulated Help Desk Incident

| Field | Details |
|---|---|
| Incident | Missing security group membership |
| Employee | Michael Carter |
| Username | mcarter |
| Department | IT |
| Workstation | GOJO |
| Domain | mydomain.com |
| Expected Security Group | IT Department |
| Status | Resolved |

## Problem Description

A newly created employee successfully authenticated to the Active Directory domain.

However, the IT Department security group was missing from the employee's current security access token.

This could prevent the employee from accessing resources assigned to that security group.

## Expected Behavior

The employee should:

- Successfully authenticate using domain credentials.
- Belong to the Domain Users group.
- Belong to the IT Department security group.
- Have the IT Department group included in the current security access token.

## Troubleshooting Process

### Step 1 — Verify the Workstation

Command:

    hostname

Result:

    GOJO

Confirmed that troubleshooting was being performed on the correct workstation.

### Step 2 — Verify the Authenticated User

Command:

    whoami

Result:

    mydomain\mcarter

Confirmed that the employee was using a domain account rather than a local account.

### Step 3 — Inspect the Security Access Token

Command:

    whoami /groups

Result:

The IT Department group was initially missing from the output.

### Step 4 — Verify Domain Account Information

Command:

    net user mcarter /domain

Initial result:

    Global Group memberships
    *Domain Users

The domain controller responded successfully, but the expected IT Department membership was missing.

### Step 5 — Inspect Active Directory Group Membership

1. Opened Active Directory Users and Computers.
2. Navigated to the Employees organizational unit.
3. Opened the IT Department group properties.
4. Selected the Members tab.
5. Confirmed that Michael Carter was missing from the group.

### Step 6 — Correct Group Membership

1. Selected Add in the Members tab.
2. Entered the employee username.
3. Verified the account using Check Names.
4. Applied and saved the membership change.

### Step 7 — Verify the Updated Directory Configuration

Command:

    net user mcarter /domain

Updated result:

    Global Group memberships
    *IT Department
    *Domain Users

This confirmed that the domain controller contained the correct group membership.

### Step 8 — Investigate the Current Login Session

The IT Department group did not immediately appear in the employee's security access token.

Additional sign-out and sign-in attempts were performed to refresh the user's authentication session.

### Step 9 — Investigate Account Identity

Windows displayed two sign-in labels:

- Michael Carter
- mcarter@mydomain.com

To determine whether separate domain accounts existed, the following commands were used:

    net user carter /domain
    net user mcarter /domain

Results:

- carter: User name could not be found.
- mcarter: Valid domain account.

The investigation confirmed that mcarter was the correct domain username.

### Step 10 — Verify the Resolution

Command:

    whoami /groups

Final result included:

    MYDOMAIN\IT Department

The security group displayed the following attributes:

- Mandatory group
- Enabled by default
- Enabled group

Both Windows sign-in options were subsequently tested and confirmed to provide the expected domain identity and IT Department membership.

## Root Cause Analysis

The initial confirmed issue was missing employee membership in the IT Department security group.

After correcting the membership, the current login session did not immediately reflect the updated configuration.

Subsequent authentication successfully produced a security access token containing the expected group.

The precise reason for the earlier unsuccessful token refresh attempts was not conclusively established.

## Final Verification

| Verification | Result |
|---|---|
| Correct workstation | Passed |
| Correct domain identity | Passed |
| Domain controller communication | Passed |
| Domain account active | Passed |
| IT Department membership in Active Directory | Passed |
| IT Department membership in security token | Passed |
| Both Windows sign-in options | Passed |

## Commands Used

| Command | Purpose |
|---|---|
| hostname | Identify the current computer |
| whoami | Identify the authenticated user |
| whoami /groups | Inspect current security token group memberships |
| net user mcarter /domain | Retrieve domain account information |
| net user carter /domain | Check whether an alternative account exists |

## Skills Demonstrated

- Active Directory troubleshooting
- Domain authentication verification
- Security group administration
- Security access token inspection
- Identity and access management
- Windows command-line diagnostics
- Systematic troubleshooting
- Root cause investigation
- Resolution verification
- Technical incident documentation

## Lessons Learned

Active Directory group membership and the group memberships present in a user's current security token are separate verification points.

Updating group membership in Active Directory does not automatically update an existing user security token.

A new authentication session is normally required for updated security group memberships to take effect.

Windows display names and user principal names may represent the same domain account.

Effective troubleshooting requires identifying the problem, testing potential causes, implementing a correction, and verifying the outcome.

## Incident Status

Resolved.

The employee successfully authenticated to the domain with the expected IT Department security group present in the current security access token.

Actual resource access permissions will be tested in a future shared folder permissions lab.

## Disclaimer

All activities were performed in an isolated personal home lab using fictional employee identities and simulated business scenarios for educational and professional development purposes.
