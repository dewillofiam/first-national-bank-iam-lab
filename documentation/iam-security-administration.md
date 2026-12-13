# IAM Security Administration

This document records the account and access administration exercises I completed in the First National Bank lab.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| Domain controller | `FNT-DC01` |
| Client | Windows 11 x64 |
| Test account | John Smith (`FNTBANK\jsmith`) |
| Department OU | IT Department |
| Security group | IT Support |
| File share | `\\FNT-DC01\BankShares` |
| Test folder | IT |

## Disable and re-enable an account

I used John Smith's account for the exercise. I disabled it in Active Directory Users and Computers. The context menu then showed **Enable Account**, confirming the account was disabled.

I re-enabled the account before continuing with the sign-in and lockout tests.

## Reset the password

I reset John Smith's password through the **Reset Password** option in Active Directory Users and Computers. The console confirmed that the password had been changed.

I selected **User must change password at next logon**. The lab password is not included in this repository.

## Test account lockout

I used the Windows 11 client to attempt to sign in as `FNTBANK\jsmith` with an incorrect password.

At first, the effective domain lockout threshold was 0 even though the custom GPO was configured for five attempts. I checked the GPO link order and corrected it so that `FNTBANK-Domain-Password-Policy` took precedence.

I verified the effective policy with:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

The effective settings showed a threshold of five invalid attempts, a 15-minute lockout duration, and a 15-minute observation window.

After the policy correction, the Windows 11 sign-in screen displayed an account lockout message. I then checked the account on the domain controller.

| Attribute | Result |
|---|---|
| Name | John Smith |
| Enabled | True |
| LockedOut | True |
| BadPwdCount | 5 |

This confirmed that the account was locked after the configured number of failed attempts.

I unlocked the account afterward. The Reset Password dialog showed the account lockout status as **Unlocked**.

## Remove security group membership

Before the change, John Smith was a member of `Domain Users` and `IT Support`.

I removed the `IT Support` membership through the account's **Properties > Member Of** tab. The follow-up view showed that `Domain Users` was the remaining group listed.

## Check folder access after group removal

After removing John Smith from `IT Support`, I used the Windows 11 client to open:

```
\\FNT-DC01\BankShares\IT
```

Windows displayed an access-denied message. This confirmed that John Smith no longer had access to the IT folder after the group membership was removed.

## Final account state

At the end of the exercise, John Smith's account was enabled and unlocked. He was no longer a member of `IT Support`.

## Screenshots

The [IAM security administration folder](../screenshots/iam-security-administration/) contains six screenshots showing the lockout, group membership before and after removal, denied access, password reset confirmation, and PowerShell lockout verification.

Do not publish lab passwords or other credentials.