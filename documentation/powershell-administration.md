# PowerShell Administration

I used PowerShell in the First National Bank lab to create Active Directory accounts, manage group membership, and check user and group information.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| Domain controller | `FNT-DC01` |
| Server | Windows Server 2022 |
| Organizational unit | `OU=IT Department,DC=fntbank,DC=local` |

## Create Active Directory users

I created two test accounts in the IT Department OU.

**Alex Morgan**

- Username: `amorgan`
- User principal name: `amorgan@fntbank.local`
- Final account status: Enabled

I reset Alex's password during the exercise and enabled the account.

**Kevin Anderson**

- Username: `kanderson`
- User principal name: `kanderson@fntbank.local`
- Final account status: Enabled

I created Kevin's account with the change-password-at-logon option enabled.

The command used was:

```powershell
$Password = Read-Host "Enter a temporary password for Kevin" -AsSecureString

New-ADUser -Name "Kevin Anderson" -GivenName "Kevin" -Surname "Anderson" -SamAccountName "kanderson" -UserPrincipalName "kanderson@fntbank.local" -Path "OU=IT Department,DC=fntbank,DC=local" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
```

The password was entered at the prompt as a secure string. It is not stored in this repository.

## Add a user to a security group

I added Kevin Anderson to the `IT Support` group:

```powershell
Add-ADGroupMember -Identity "IT Support" -Members kanderson
```

I checked the group membership with:

```powershell
Get-ADGroupMember -Identity "IT Support" | Select-Object Name,SamAccountName
```

The output listed:

| Name | Username |
|---|---|
| Alex Morgan | `amorgan` |
| Kevin Anderson | `kanderson` |

Both accounts were members of IT Support when I ran the check.

## Check user information

I checked Kevin's account status with:

```powershell
Get-ADUser kanderson -Properties Enabled | Select-Object Name,SamAccountName,Enabled
```

The output showed Kevin Anderson, `kanderson`, with `Enabled = True`.

Alex's account was also checked and showed `Enabled = True`.

## Check group properties

I used the following command to check the IT Support group:

```powershell
Get-ADGroup "IT Support" -Properties GroupScope,GroupCategory | Select-Object Name,GroupScope,GroupCategory
```

The output showed:

| Name | Group scope | Group category |
|---|---|---|
| IT Support | Global | Security |

## Commands practiced

- `New-ADUser` to create user accounts
- `Read-Host -AsSecureString` to enter a password securely
- `Add-ADGroupMember` to add a user to a group
- `Get-ADUser` to check account details
- `Get-ADGroupMember` to list group members
- `Get-ADGroup` to check group properties

## Screenshot

The [PowerShell screenshot folder](../screenshots/powershell/) contains the user and group verification screenshot from the Windows Server PowerShell session.

These commands were run in a virtual lab. The examples are included so the steps can be reviewed and repeated.