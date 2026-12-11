# Department User and Folder Access Testing

This document records the department file-share access tests performed in the First National Bank IAM training lab.

## Lab resources

- Domain: `fntbank.local`
- NetBIOS domain: `FNTBANK`
- File server: `FNT-DC01`
- Shared folder: `\\FNT-DC01\BankShares`
- Department folders: `Finance`, `IT`, and `Management`
- Client: Windows 11 x64 virtual machine

## Test results recorded from the lab

| Test account | Finance | IT | Management |
|---|---|---|---|
| John Smith (`FNTBANK\jsmith`) | Access denied | Access granted | Access denied |
| Michael Johnson (`mjohnson@fntbank.local`) | Access granted | Access denied | Not recorded |
| Williams (`swilliams@fntbank.local`) | Access denied | Not recorded | Access granted |

“Not recorded” means that a result for that particular user-folder combination has not been confirmed in the screenshots available for this documentation. It is not being treated as either granted or denied.

## Observations

- John Smith was able to open the IT department folder and see the test file named `IT Text`.
- John Smith received an access-denied message when attempting to open Finance and Management.
- Michael Johnson was able to open Finance and see the test file named `Finance text`.
- Michael Johnson received an access-denied message when attempting to open IT.
- Williams was able to open Management and see the test file named `management text`.
- Williams received an access-denied message when attempting to open Finance.

## Outcome

The confirmed tests demonstrate that access is being restricted by department. A user could open the department folder for which access was confirmed and received an access-denied message for tested folders outside that user's department.

## Evidence status

The confirmed access results are documented above. The repository's current screenshot folders focus on Group Policy, IAM security administration, and PowerShell administration. Additional screenshots for the department share and its share/NTFS permissions can be added if you want this section to have visual evidence as well.

## Project status

The department access tests are complete to the extent recorded in the results table. Combinations marked “Not recorded” remain unverified and should not be described as granted or denied.
