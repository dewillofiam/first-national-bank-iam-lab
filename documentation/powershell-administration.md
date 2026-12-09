# PowerShell Administration

This document records the PowerShell administration exercises for the First National Bank IAM training lab. The goal is to document the commands, their purpose, and the observed results so the work can be reviewed later.

> **Learning note:** These are guided lab exercises. The commands are included as learning evidence, not as a claim of professional PowerShell experience. Results should be recorded only after they have been observed in the virtual lab.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| NetBIOS domain | `FNTBANK` |
| Domain controller | `FNT-DC01` |
| Server OS | Windows Server 2022 |
| Test organizational unit | `OU=IT Department,DC=fntbank,DC=local` |

## Planned exercises and status

### 1. Create an Active Directory user

**Test account:** Alex Morgan (`amorgan`)

**Intended location:** IT Department OU

The following command is prepared for the lab. It prompts for a temporary password as a secure string rather than placing a password directly in the command or repository.

```powershell
$Password = Read-Host "Enter a temporary password for Alex Morgan" -AsSecureString
New-ADUser `
    -Name "Alex Morgan" `
    -GivenName "Alex" `
    -Surname "Morgan" `
    -SamAccountName "amorgan" `
    -UserPrincipalName "amorgan@fntbank.local" `
    -Path "OU=IT Department,DC=fntbank,DC=local" `
    -AccountPassword $Password `
    -Enabled $true `
    -ChangePasswordAtLogon $true
```

**Expected outcome:** An enabled AD user named Alex Morgan with logon name `amorgan` is created in the IT Department OU and is required to change the temporary password at first logon.

**Status:** Pending verification. The command has been provided for execution; a successful result has not yet been recorded in this document.

### 2. Add a user to a security group

**Status:** Pending.

Record the selected account and group, the command used, and a verification of the resulting membership after the exercise is performed.

### 3. Retrieve user and group information

**Status:** Pending.

Record the query commands and the relevant output after they are run in the lab.

### 4. Check an account's status

**Status:** Pending.

Record the account-status query and the observed enabled or disabled state.

## Evidence and documentation standard

For each exercise, capture:
- The command used, with passwords and other secrets excluded.
- A brief explanation of the command's purpose.
- The actual output or a screenshot showing the result.
- A verification step confirming the resulting Active Directory state.

Do not publish passwords, password hashes, recovery keys, or other credentials. Do not describe a planned command as successfully completed until its result has been verified.

## Interview preparation

This repository documents a learning project. It is appropriate to describe these activities as guided hands-on lab practice and to explain the commands using the notes here. It should not imply prior professional PowerShell experience.
