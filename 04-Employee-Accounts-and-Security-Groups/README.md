# Lab 04 — Employee Accounts and Security Groups

## Objective

Practice employee onboarding, Active Directory user administration, security group management, and domain authentication in a simulated business environment.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Windows Server Manager
- Windows Command Prompt
- Oracle VirtualBox

## Business Scenario

A new employee has joined the company's IT department.

As the IT help desk technician, my responsibilities include creating the employee's domain account, assigning appropriate security group membership, and verifying successful authentication.

## Lab Environment

| Configuration | Value |
|---|---|
| Domain | mydomain.com |
| Domain Controller | SERVER2025-PC |
| Client Workstation | GOJO |
| Organizational Unit | Employees |
| Department | IT |

## Employee Account Configuration

| Setting | Value |
|---|---|
| First Name | Michael |
| Last Name | Carter |
| Username | mcarter |
| User Principal Name | mcarter@mydomain.com |
| Organizational Unit | Employees |
| Account Status | Enabled |
| Password Change at Next Logon | Required during onboarding |

All employee identities are fictional and used exclusively for lab purposes.

## Security Group Configuration

| Group Name | Group Scope | Group Type |
|---|---|---|
| IT Department | Global | Security |
| Sales Department | Global | Security |

## Implementation

### Step 1 — Create an Employee Account

1. Opened Server Manager.
2. Navigated to Active Directory Users and Computers.
3. Selected the Employees organizational unit.
4. Created a new user account.
5. Configured the employee's username and temporary password.
6. Required the employee to change the password at the next logon.

### Step 2 — Create Security Groups

1. Selected the Employees organizational unit.
2. Created the IT Department group.
3. Created the Sales Department group.
4. Configured both groups with Global scope and Security type.

### Step 3 — Assign Group Membership

1. Opened the employee account properties.
2. Navigated to the Member Of tab.
3. Assigned the employee to the IT Department security group.
4. Verified group membership through Active Directory.

### Step 4 — Test Employee Authentication

1. Accessed the GOJO workstation.
2. Signed in using the employee's domain credentials.
3. Changed the temporary password.
4. Verified the authenticated domain identity.

## Verification Commands

### Identify the workstation

    hostname

Expected result:

    GOJO

### Identify the authenticated user

    whoami

Expected result:

    mydomain\mcarter

### Verify domain account information

    net user mcarter /domain

This command retrieves domain account information, including account status, password settings, and group membership.

### Verify current security group membership

    whoami /groups

This command displays group memberships associated with the current user's security access token.

## Organizational Units vs. Security Groups

| Feature | Organizational Unit | Security Group |
|---|---|---|
| Organizes directory objects | Yes | Not its primary purpose |
| Supports Group Policy linking | Yes | No |
| Supports administrative delegation | Yes | Can be used to assign delegated permissions |
| Assigns resource permissions | Not directly | Yes |
| Example | Employees | IT Department |

## Troubleshooting

During verification, the IT Department security group was initially missing from the employee's security access token.

Further investigation revealed that the employee was initially missing from the group's membership list.

The membership was corrected, and subsequent authentication and command-line verification confirmed the IT Department group was present in the user's security token.

A separate troubleshooting report documents this incident in greater detail.

## Final Verification Results

| Test | Status |
|---|---|
| Employee account creation | Passed |
| IT Department group creation | Passed |
| Sales Department group creation | Passed |
| Domain Users membership | Passed |
| IT Department membership | Passed |
| Initial password change | Passed |
| Domain authentication | Passed |
| Security access token verification | Passed |

## Skills Demonstrated

- Active Directory user administration
- Employee onboarding
- Organizational unit management
- Security group creation
- Group membership management
- Identity and access management fundamentals
- Domain authentication
- Password management
- Windows command-line verification
- Technical troubleshooting
- Technical documentation

## Lessons Learned

Organizational units help administrators organize directory objects, delegate administration, and apply Group Policy.

Security groups simplify access management by allowing permissions to be assigned collectively instead of individually.

Domain accounts provide centralized identity management across domain-connected computers.

Changes to security group membership may require a new login session before they are reflected in the user's security access token.

Administrators should verify account configuration and authentication rather than assuming that a configuration change was successful.

## Lab Status

Completed.

Employee account creation, security group configuration, group membership, and domain authentication were successfully verified.

Actual shared folder access permissions will be configured and tested in a future lab.

## Disclaimer

All activities were performed in an isolated personal home lab using fictional employee identities and simulated business scenarios for educational and professional development purposes.
