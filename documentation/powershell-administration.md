# PowerShell Administration

This document records the PowerShell administration exercises completed in the First National Bank IAM training lab. The goal was to create and manage Active Directory users, work with security-group membership, and retrieve user and group information.

> **Learning note:** These are guided hands-on lab exercises. The commands are included as learning evidence, not as a claim of professional PowerShell experience.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| NetBIOS domain | `FNTBANK` |
| Domain controller | `FNT-DC01` |
| Server OS | Windows Server 2022 |
| Test organizational unit | `OU=IT Department,DC=fntbank,DC=local` |

## Completed exercises

### 1. Create Active Directory users

Two test accounts were created in the IT Department OU using PowerShell.

**Alex Morgan**
- Display name: Alex Morgan
- Username: `amorgan`
- User principal name: `amorgan@fntbank.local`
- Final verified state: Enabled
- Password was reset during the exercise, and the account was subsequently enabled.

**Kevin Anderson**
- Display name: Kevin Anderson
- Username: `kanderson`
- User principal name: `kanderson@fntbank.local`
- Created with the account enabled and the change-password-at-logon option set.
- Verified with `Get-ADUser`; the result showed `Enabled = True`.

Example command used to create Kevin Anderson:

```powershell
$Password = Read-Host "Enter a temporary password for Kevin" -AsSecureString

New-ADUser -Name "Kevin Anderson" -GivenName "Kevin" -Surname "Anderson" -SamAccountName "kanderson" -UserPrincipalName "kanderson@fntbank.local" -Path "OU=IT Department,DC=fntbank,DC=local" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
```

The password was entered interactively as a secure string and is not included in this repository.

### 2. Add users to a security group

Added Kevin Anderson to the `IT Support` group:

```powershell
Add-ADGroupMember -Identity "IT Support" -Members kanderson
```

The command completed without an error. Group membership was then checked with:

```powershell
Get-ADGroupMember -Identity "IT Support" | Select-Object Name,SamAccountName
```

**Observed members in the verification output:**

| Name | SamAccountName |
|---|---|
| Alex Morgan | `amorgan` |
| Kevin Anderson | `kanderson` |

This output verifies that both accounts were members of the group at the time of the check.

### 3. Retrieve user and group information

Verified Kevin Anderson's account status:

```powershell
Get-ADUser kanderson -Properties Enabled | Select-Object Name,SamAccountName,Enabled
```

**Observed result:** Kevin Anderson, `kanderson`, `Enabled = True`.

Retrieved the IT Support group properties:

```powershell
Get-ADGroup "IT Support" -Properties GroupScope,GroupCategory | Select-Object Name,GroupScope,GroupCategory
```

**Observed result:**

| Name | GroupScope | GroupCategory |
|---|---|---|
| IT Support | Global | Security |

### 4. Check an account's status

The account-status check above confirmed that Kevin Anderson's account was enabled. Alex Morgan's account was also checked during the exercise and showed `Enabled = True`.

## Summary of demonstrated tasks

- Created Active Directory test users with `New-ADUser`.
- Used `Read-Host -AsSecureString` to enter a temporary password without placing it in the command text.
- Reset and enabled an account during the Alex Morgan exercise.
- Added a user to a security group with `Add-ADGroupMember`.
- Retrieved user details with `Get-ADUser`.
- Retrieved group membership with `Get-ADGroupMember`.
- Retrieved group scope and category with `Get-ADGroup`.

## Evidence and documentation standard

The PowerShell verification screenshot is stored in `screenshots/powershell/powershell-user-group-verification.png`. The screenshot records the user and group verification performed in the Windows Server 2022 PowerShell session. Do not publish passwords, password hashes, recovery keys, or other credentials.

## Interview preparation

This repository documents a learning project. It is appropriate to describe these activities as guided hands-on lab practice and to explain the commands using these notes. It should not imply prior professional PowerShell experience.
