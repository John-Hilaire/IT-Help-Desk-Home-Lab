# Lab 06 — Password Resets and Help Desk Ticket Management

## Objective

Develop practical IT help desk skills by performing an Active Directory password reset, verifying successful employee authentication, and documenting the resolution of a simulated support incident.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Oracle VirtualBox
- Simulated IT help desk ticketing system

## Simulated Help Desk Ticket

| Field | Details |
|---|---|
| Incident Number | INC0000001 |
| Assigned Technician | John Hilaire |
| Caller | Michael Carter |
| Department | IT |
| Workstation | GOJO |
| Category | Account and Authentication |
| Subcategory | Password Reset |
| Priority | P4 - Low |
| Initial Status | Open |
| Final Status | Resolved |

## Problem Description

An employee contacted the IT help desk after forgetting their domain account password.

The employee required a password reset to regain access to their Windows workstation and domain account.

## Lab Environment

| Configuration | Value |
|---|---|
| Domain Controller | SERVER2025-PC |
| Operating System | Windows Server 2025 |
| Domain | mydomain.com |
| Employee Username | mcarter |
| User Principal Name | mcarter@mydomain.com |
| Organizational Unit | Employees |
| Security Group | IT Department |
| Client Workstation | GOJO |

## Troubleshooting and Resolution Process

### Step 1 — Verify Employee Identity

Before performing a password reset, an IT support technician must verify the employee's identity according to company security policies.

For this simulated incident, employee identity verification was assumed to have been completed.

### Step 2 — Locate the Employee Account

1. Opened Server Manager on Windows Server 2025.
2. Accessed Active Directory Users and Computers.
3. Navigated to the Employees organizational unit.
4. Located the Michael Carter user account.

### Step 3 — Reset the Employee Password

1. Right-clicked the employee account.
2. Selected Reset Password.
3. Entered and confirmed a new temporary password.
4. Enabled User must change password at next logon.
5. Left the account unlock option unchecked.
6. Applied the password reset.

The account unlock option was not selected because this incident involved a forgotten password rather than a confirmed account lockout.

### Step 4 — Test Employee Authentication

1. Accessed the GOJO workstation.
2. Signed out of the existing employee session.
3. Signed in using the domain username and temporary password.
4. Completed the required password change.
5. Successfully accessed the Windows desktop.

### Step 5 — Document the Incident

Recorded the troubleshooting actions, password reset procedure, authentication results, and incident resolution in a simulated help desk ticket.

No passwords were recorded in the ticket documentation.

## Password Reset vs. Password Change

| Feature | Password Reset | Password Change |
|---|---|---|
| Performed By | Authorized administrator | Account owner |
| Existing Password Required | No | Normally yes |
| Typical Use | Forgotten password or account recovery | Routine password update |
| Administrative Permissions | Required | Not normally required |

## Security Best Practices

- Verify the employee's identity before resetting a password.
- Follow organizational password policies.
- Use strong temporary passwords.
- Require a password change at the next logon when appropriate.
- Communicate temporary credentials through an approved secure method.
- Never include passwords in help desk tickets.
- Verify that the employee has regained access.
- Document all relevant administrative actions.
- Follow least privilege principles.

## Verification Results

| Verification | Result |
|---|---|
| Employee account located | Passed |
| Administrative password reset | Passed |
| Password change requirement configured | Passed |
| Temporary password authentication | Passed |
| Employee password change | Passed |
| Successful Windows login | Passed |
| Incident resolution documented | Passed |

## Help Desk Work Notes

Incident: INC0000001

- Employee identity verification assumed for the simulation.
- Located the employee account in Active Directory.
- Reset the employee's domain password.
- Required a password change at the next logon.
- Confirmed successful authentication on GOJO.
- Verified that the employee regained access.

## Resolution Notes

The employee's domain password was successfully reset using Active Directory Users and Computers.

The employee changed the temporary password during the next sign-in and successfully regained access to the workstation.

Resolution Code: Solved (Permanently)

Incident Status: Resolved

## ServiceNow Integration

A ServiceNow Developer account was created to support future hands-on IT service management training.

However, requests for new Personal Developer Instances were temporarily unavailable due to scheduled maintenance.

As a result, this incident was documented using a simulated help desk ticket rather than a live ServiceNow instance.

Future labs will incorporate ServiceNow when a developer instance becomes available.

## Skills Demonstrated

- Active Directory user administration
- Administrative password resets
- Domain authentication
- Account recovery
- Identity and access management fundamentals
- Password security best practices
- IT help desk operations
- Incident documentation
- Troubleshooting and resolution verification
- IT service management fundamentals

## Lessons Learned

Password resets and account unlocking are separate administrative tasks.

Employee identity should be verified before performing sensitive account recovery operations.

Requiring a password change at the next logon allows employees to establish their own private passwords.

A help desk incident should not be considered resolved until the requested functionality has been verified.

Clear documentation helps maintain accountability and supports future troubleshooting.

## Lab Status

Completed.

The Active Directory password reset and subsequent employee authentication were successfully verified.

Live ServiceNow ticket management remains pending developer instance availability.

## Disclaimer

All activities were performed in an isolated personal home lab using fictional employee identities and simulated business scenarios for educational and professional development purposes.
