# Active Directory Setup

This document covers the Active Directory Domain Services setup for the First National Bank lab.

## Server and domain details

| Item | Value |
|---|---|
| Server name | `FNT-DC01` |
| Operating system | Windows Server 2022 Standard Evaluation |
| Deployment | New forest |
| Domain | `fntbank.local` |
| NetBIOS name | `FNTBANK` |
| Server IPv4 address | `192.168.192.10` |
| DNS role | Installed with AD DS |
| Global Catalog | Enabled |
| Forest and domain functional level | Windows Server 2016 |

## Installation

I installed the Active Directory Domain Services role and promoted the server as the first domain controller in a new forest.

During the promotion wizard, I entered `fntbank.local` as the root domain name. I selected DNS Server and Global Catalog. The wizard proposed `FNTBANK` as the NetBIOS name.

DNS delegation was left unchecked. The wizard displayed a delegation warning because there was no parent DNS zone configured for this private lab domain. The prerequisite checks passed and the promotion completed. The server restarted and displayed the domain sign-in.

## Verification

I checked the domain controller from an elevated PowerShell session:

```powershell
Get-ADDomainController -Identity $env:COMPUTERNAME
```

The output showed:

- Domain: `fntbank.local`
- Forest: `fntbank.local`
- Host name: `FNT-DC01.fntbank.local`
- IPv4 address: `192.168.192.10`
- Global Catalog: `True`
- LDAP port: `389`
- SSL port: `636`

I also opened Active Directory Users and Computers and confirmed that the domain was available. The Finance, IT, and Management department organizational units and the Workstations OU were visible.

## Windows 11 domain join

The Windows 11 client was joined to `fntbank.local`. The confirmation message displayed:

`Welcome to the fntbank.local domain.`

The client was then available for the domain user, Group Policy, and folder access exercises.

## Screenshots

The [Active Directory setup folder](../screenshots/active-directory-setup/) contains four screenshots:

1. Server Manager showing the AD DS server.
2. Active Directory Users and Computers showing the domain and organizational units.
3. DNS Manager showing the `fntbank.local` forward lookup zone.
4. Windows 11 confirmation after joining the domain.

## DNS note

The DNS delegation warning did not prevent this standalone lab deployment. No public or parent DNS zone was configured to delegate `fntbank.local`. In an environment with an existing parent DNS zone, delegation requirements would need to be reviewed.

## Lab note

This is a fictional training environment. Do not add real user information, passwords, recovery keys, or production configuration details to the repository.