# Department User and Folder Access Testing

This document records the department user, security-group, folder-permission, and access tests performed in the First National Bank IAM training lab.

## Lab resources

- Domain: `fntbank.local`
- NetBIOS domain: `FNTBANK`
- File server: `FNT-DC01`
- Shared folder: `\\FNT-DC01\BankShares`
- Local folder path: `C:\BankShares`
- Department folders: `Finance`, `IT`, and `Management`
- Client: Windows 11 x64 virtual machine

## Department users and groups

| Department | Test user | Security group |
|---|---|---|
| IT | John Smith (`FNTBANK\jsmith`) | IT Support |
| Finance | Michael Johnson (`mjohnson@fntbank.local`) | Finance Users |
| Management | Sarah Williams (`swilliams@fntbank.local`) | Management Users |

## Folder permissions

The `BankShares` directory contains separate Finance, IT, and Management folders.

The department folder permissions were configured to grant the corresponding department security group Modify access:

- Finance folder: Finance Users
- IT folder: IT Support
- Management folder: Management Users

The Finance permission review also documented the removal of the general `Users` permission entry. The Finance Users group was then shown with Modify permission.

## Access test results

Each test user signed in to the Windows client with their own department account and attempted to open the department folders.

| Test account | Department folder tested | Result |
|---|---|---|
| John Smith | IT | Access granted |
| John Smith | Finance | Access denied |
| Michael Johnson | Finance | Access granted |
| Michael Johnson | IT | Access denied |
| Sarah Williams | Management | Access granted |
| Sarah Williams | Finance | Access denied |

These are the access results confirmed during the tests described above. Other user-folder combinations are not recorded here as tested results.

## Observations

- John Smith successfully accessed the IT folder and was denied access to Finance.
- Michael Johnson successfully accessed the Finance folder and was denied access to IT.
- Sarah Williams successfully accessed the Management folder and was denied access to Finance.
- The results demonstrate department-based access control for the folder combinations tested.

## Screenshot evidence

The screenshots are stored in `screenshots/user-and-group-management/`.

| Screenshot | Evidence |
|---|---|
| `01 IT department users and group.png` | IT department user and group |
| `02 management department users and group.png` | Management department user and group |
| `03 finance department users and group.png` | Finance department user and group |
| `04 IT support group members.png` | Members of IT Support |
| `05 management group members.png` | Members of Management Users |
| `06 finance group members.png` | Members of Finance Users |
| `07 bankshares folder structure.png` | Finance, IT, and Management folder structure |
| `08 configured finance folder permissions .png` | Finance folder permission configuration |
| `09configured IT folder permissions .png` | IT folder permission configuration |
| `10 configured management folder permissions .png` | Management folder permission configuration |
| `11 finance permissions before removal.png` | Finance permissions before removing the general Users entry |
| `12 finance general users permission removed.png` | Finance permissions after removing the general Users entry |
| `13 finance users modify permission.png` | Finance Users group configured with Modify permission |
| `14 IT folder access granted for john smith.png` | John Smith successfully accessed the IT folder |
| `15 Finance folder access denied for john smith.png` | John Smith was denied access to the Finance folder |
| `16 Finance folder access granted for michael johnson.png` | Michael Johnson successfully accessed the Finance folder |
| `17 IT folder access denied for Michael Johnson.png` | Michael Johnson was denied access to the IT folder |
| `18 management folder access granted for sarah williams.png` | Sarah Williams successfully accessed the Management folder |
| `19 finance folder access denied for sarah williams.png` | Sarah Williams was denied access to the Finance folder |

## Outcome

The department accounts, security groups, and folder permissions were configured and tested. The successful and denied access results above provide evidence that users could access their assigned department folder while access to the tested non-department folder was denied. The screenshot evidence for the documented access tests is uploaded to the repository.
