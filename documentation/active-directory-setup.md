# Active Directory Domain Setup

This document records the Active Directory Domain Services (AD DS) deployment completed in the First National Bank IAM training lab.

## Lab configuration

| Item | Value |
|---|---|
| Server name | `FNT-DC01` |
| Operating system | Windows Server 2022 Standard Evaluation |
| Deployment type | New forest |
| Root domain | `fntbank.local` |
| NetBIOS domain name | `FNTBANK` |
| Domain controller IPv4 | `192.168.192.10` |
| DNS role | Installed with AD DS |
| Global Catalog | Enabled |

The forest and domain functional levels shown during promotion were Windows Server 2016.

## Deployment summary

The Active Directory Domain Services role was installed, and the server was promoted as the first domain controller in a new forest named `fntbank.local`.

During the wizard:

1. **Deployment Configuration:** Selected the option to add a new forest.
2. **Root domain name:** Entered `fntbank.local`.
3. **Domain Controller Options:** Selected DNS Server and Global Catalog. The wizard showed Windows Server 2016 for the forest and domain functional levels.
4. **DNS Options:** Left DNS delegation unchecked. The wizard displayed a delegation warning because it could not find an authoritative parent zone. For this standalone lab domain, no parent-zone delegation was configured.
5. **Additional Options:** The wizard proposed the NetBIOS name `FNTBANK`.
6. **Prerequisites Check:** The wizard reported that all prerequisite checks passed.
7. **Installation:** Completed the promotion process. The server restarted and the domain administrator sign-in appeared as `FNTBANK\Administrator`.

## Verification

After the restart, the domain controller information was checked in an elevated PowerShell session:

```powershell
Get-ADDomainController -Identity $env:COMPUTERNAME
```

The displayed output confirmed:

- Domain: `fntbank.local`
- Forest: `fntbank.local`
- Host name: `FNT-DC01.fntbank.local`
- IPv4 address: `192.168.192.10`
- Global Catalog: `True`
- LDAP port: `389`
- SSL port: `636`

## Important DNS note

The DNS delegation warning in the wizard did not prevent the deployment. In this lab, `fntbank.local` is a private training domain and no public or parent DNS zone was configured to delegate it. The warning would need further attention in an environment where an existing parent DNS zone is expected to resolve this child domain.

## Next steps

- Verify the forward lookup zone for `fntbank.local`.
- Check that the domain controller has the expected AD DNS records, including service (SRV) records.
- Create organizational units, security groups, and test user accounts.
- Join a Windows client to `fntbank.local`.
- Test Group Policy and access permissions.

## Security and privacy

This is a fictional lab. Do not add real user data, passwords, recovery keys, or production configuration secrets to this repository.
