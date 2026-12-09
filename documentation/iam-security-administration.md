# IAM Security Administration

This document records the IAM security administration exercises performed in the First National Bank virtual lab.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| NetBIOS domain | `FNTBANK` |
| Domain controller | `FNT-DC01` |
| Client | Windows 11 x64 |
| Test user | John Smith (`FNTBANK\\jsmith`) |
| Department OU | `IT Department` |
| Department security group | `IT Support` |
| File share | `\\\\FNT-DC01\\BankShares` |
| Test folder | `IT` |

## 1. Disable a test user account

John Smith was selected as the test account because the lab contained three department test users and no separate dedicated test account.

The account was disabled through Active Directory Users and Computers. The context menu subsequently displayed **Enable Account**, confirming that the account was disabled.

The account was later re-enabled so that authentication and account lockout testing could continue.

## 2. Reset the user's password

The password for John Smith was reset through the **Reset Password** option in Active Directory Users and Computers.

The console displayed the confirmation message:

`The password for John Smith has been changed.`

The **User must change password at next logon** option was selected. The new password is a lab credential and is intentionally not recorded in this repository.

## 3. Test failed login attempts

The Windows 11 client was used to attempt domain sign-in as `FNTBANK\\jsmith` with an incorrect password.

During troubleshooting, the domain controller's effective account lockout threshold was found to be 0 (disabled), even though the custom GPO showed a threshold of five attempts. The custom GPO link precedence was corrected and the effective domain policy was verified before the final lockout test.

## 4. Verify account lockout

The effective domain policy was confirmed with `Get-ADDefaultDomainPasswordPolicy`:

- Lockout threshold: 5 invalid logon attempts
- Lockout duration: 15 minutes
- Lockout observation window: 15 minutes

After the policy precedence correction, the Windows 11 sign-in screen displayed:

`The referenced account is currently locked out and may not be logged on to.`

The domain controller then reported the following result from Active Directory PowerShell:

| Attribute | Verified result |
|---|---|
| Name | John Smith |
| Enabled | True |
| LockedOut | True |
| BadPwdCount | 5 |

This verifies that the account lockout policy was enforced and the account lockout state was visible on the domain controller.

John Smith's account was subsequently unlocked. The Reset Password dialog displayed **Account Lockout Status on this Domain Controller: Unlocked**.

## 5. Remove a user from a security group

In John Smith's **Properties > Member Of** tab, the account was listed as a member of:

- `Domain Users`
- `IT Support`

The `IT Support` membership was removed through the graphical interface. A subsequent screenshot showed that only `Domain Users` remained in the Member Of list.

## 6. Confirm access removal

After removing John Smith from `IT Support`, the Windows 11 client was used to access the file share:

`\\FNT-DC01\BankShares\IT`

Windows displayed an access-denied message:

`Windows cannot access \\fnt-DC01\BankShares\IT. You do not have permission to access this resource.`

This confirms that the user could no longer access the IT department folder after removal from the security group.

## Final test account state

At the end of the exercise, John Smith was enabled and unlocked, but was no longer a member of `IT Support`. This preserved the result of the group-membership removal and access-denial test.

## Validation checklist

- [x] Disable a test user account.
- [x] Reset a user's password.
- [x] Test failed login attempts.
- [x] Verify account lockout on the client and domain controller.
- [x] Remove a user from a security group.
- [x] Confirm that access is removed when permissions are no longer granted.

## Evidence to add

Add the original screenshots from the lab showing:
- The disabled account context-menu option.
- The password reset confirmation.
- The Windows 11 account lockout message.
- The domain controller PowerShell output showing `LockedOut = True`.
- The Member Of tab before and after removing `IT Support`.
- The Windows 11 access-denied message for the IT department folder.

Do not publish the temporary password or any other credentials.

## Next lab task

Proceed to PowerShell administration: create a user, add a user to a security group, retrieve user and group information, check account status, and document the commands and results.
