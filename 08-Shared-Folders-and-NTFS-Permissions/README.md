# Lab 08 — Shared Folders and NTFS Permissions

## Objective

Configure a departmental network share, implement group-based access controls, troubleshoot file access issues, and verify authorized and unauthorized access.

## Technologies Used

- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services
- Active Directory Users and Computers
- SMB
- NTFS
- PowerShell
- Command Prompt
- Oracle VirtualBox

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | mydomain.com |
| Domain Controller | SERVER2025-PC |
| Server IP Address | 192.168.1.10 |
| Workstation | GOJO |
| Local Folder | C:\SharedFolders\IT |
| Network Share | \\SERVER2025-PC\IT |
| SMB Port | TCP 445 |

## User Accounts

| User | Username | Department |
|---|---|---|
| Michael Carter | mcarter | IT |
| Sarah Mitchell | smitchell | Sales |

## SMB Share Permissions

| Security Group | Permissions |
|---|---|
| IT Department | Change and Read |
| Domain Admins | Full Control |

The default Everyone permission was removed to restrict network access.

## NTFS Permissions

| Principal | Permissions |
|---|---|
| Administrators | Full Control |
| SYSTEM | Full Control |
| IT Department | Modify |

Permission inheritance was disabled on the IT folder. Inherited permissions were converted into explicit permissions before unnecessary entries were removed.

Administrative and SYSTEM access were preserved.

## Implementation

1. Created the departmental shared folder.
2. Configured SMB share permissions.
3. Disabled NTFS permission inheritance.
4. Removed unnecessary permission entries.
5. Assigned Modify permissions to the IT Department security group.
6. Tested network access from GOJO.
7. Troubleshot missing share configuration and incorrect share permissions.
8. Verified authorized file creation, reading, modification, and deletion.
9. Created a separate Sales Department test account.
10. Verified that unauthorized access was denied.

## Troubleshooting

### Issue 1 — Network Share Unavailable

The client initially could not access the IT network share.

Tested SMB connectivity using PowerShell:

```powershell
Test-NetConnection SERVER2025-PC -Port 445
```

TCP connectivity was successful.

Checked available shares on the server:

```cmd
net share
```

The IT share was missing.

### Resolution

Enabled Advanced Sharing and verified that the IT share appeared in the server's share list.

The reason the original configuration was not retained was not established.

### Issue 2 — Insufficient Write Permissions

The authorized employee could open the shared folder but could not create a file.

Inspection revealed that the IT Department group was missing from the share permissions and Everyone was present.

### Resolution

Removed Everyone, restored the intended group-based share permissions, and verified that the configuration was saved.

The employee was then able to create, modify, read, and delete a test file.

## Simulated Help Desk Incident

| Field | Details |
|---|---|
| Incident Number | INC0000003 |
| Caller | Michael Carter |
| Department | IT |
| Workstation | GOJO |
| Category | Access and Permissions |
| Priority | P4 - Low |
| Status | Resolved |

### Issue

The employee required access to the departmental shared folder.

### Root Cause

The SMB share was initially unavailable, and the subsequent share configuration did not contain the intended departmental permissions.

### Resolution

Configured the SMB share and NTFS permissions, corrected the share configuration, and verified successful access using the employee's domain account.

## Verification Results

| Test | Result |
|---|---|
| SMB TCP port 445 connectivity | Passed |
| Network share availability | Passed |
| Authorized folder access | Passed |
| File creation | Passed |
| File reading and modification | Passed |
| File deletion | Passed |
| Unauthorized Sales Department access | Denied as expected |

## Screenshot Evidence

- `01-share-permissions.png`
- `02-ntfs-permissions.png`
- `03-successful-share-access.png`
- `04-unauthorized-access-denied.png`

## Skills Demonstrated

- SMB network share administration
- NTFS permission management
- Permission inheritance
- Active Directory security groups
- Role-based access control
- Principle of least privilege
- Network and permission troubleshooting
- Help desk incident documentation

## Lessons Learned

When accessing a shared folder over the network, both SMB share permissions and NTFS permissions apply.

Effective access is limited by the more restrictive combination of the two permission sets.

When accessing a folder locally, NTFS permissions apply without SMB share permissions.

Testing both authorized and unauthorized users is important for verifying that access controls function as intended.

## Lab Status

Completed — departmental access and security restrictions successfully verified.

## Disclaimer

This project was performed in an isolated virtual home lab using simulated employee accounts and help desk incidents. No production systems or actual employee information were involved.
