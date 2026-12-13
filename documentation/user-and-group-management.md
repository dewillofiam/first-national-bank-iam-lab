# User and Group Management

This document records the department accounts, security groups, shared folders, and access tests completed in the First National Bank lab.

## Lab resources

- Domain: `fntbank.local`
- Domain controller: `FNT-DC01`
- Shared folder: `\\FNT-DC01\BankShares`
- Local folder path: `C:\BankShares`
- Department folders: Finance, IT, and Management
- Client: Windows 11 x64

## Department accounts and groups

| Department | Test user | Security group |
|---|---|---|
| IT | John Smith (`FNTBANK\jsmith`) | IT Support |
| Finance | Michael Johnson (`mjohnson@fntbank.local`) | Finance Users |
| Management | Sarah Williams (`swilliams@fntbank.local`) | Management Users |

## Folder permissions

The `BankShares` share contains separate folders for Finance, IT, and Management. Each department group was assigned Modify access to its corresponding folder:

- Finance folder: Finance Users
- IT folder: IT Support
- Management folder: Management Users

During the Finance permission review, I removed the general `Users` permission entry. The Finance Users group was shown with Modify permission afterward.

## Access tests

I signed in to the Windows 11 client with each department account and tested the folder access shown below.

| Account | Folder tested | Result |
|---|---|---|
| John Smith | IT | Access granted |
| John Smith | Finance | Access denied |
| Michael Johnson | Finance | Access granted |
| Michael Johnson | IT | Access denied |
| Sarah Williams | Management | Access granted |
| Sarah Williams | Finance | Access denied |

These are the combinations tested and recorded in the screenshots. I have not listed other combinations as tested.

## What the tests showed

John Smith could open the IT folder but could not open Finance. Michael Johnson could open Finance but was denied access to IT. Sarah Williams could open Management but was denied access to Finance.

The results show that the department permissions worked for the combinations tested.

## Screenshots

The [User and Group Management folder](../screenshots/user-and-group-management/) contains screenshots of:

- Department users and security groups
- Group membership
- The BankShares folder structure
- Finance, IT, and Management folder permissions
- The Finance permission change
- Successful and denied access tests for the three department accounts

## Result

The department accounts and groups were created and the folder permissions were configured. The access tests above confirmed the expected result for each tested account and folder combination.