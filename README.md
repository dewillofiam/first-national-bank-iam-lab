# First National Bank IAM Lab

A hands-on Identity and Access Management (IAM) lab built with VMware Workstation and Windows Server 2022. The project documents an Active Directory domain deployment, DNS and IPv4 configuration, user and group administration, Group Policy, account security, and PowerShell administration.

> **Lab environment only:** First National Bank is a fictional training environment. Do not use real customer information, production credentials, or sensitive data in this repository.

## Project goals

- Deploy a Windows Server domain controller in VMware.
- Configure static IPv4 addressing and DNS.
- Install and configure Active Directory Domain Services (AD DS).
- Create and organize users, groups, and organizational units.
- Apply and verify Group Policy settings, including account lockout controls.
- Join a Windows client to the domain.
- Test authentication and department file-share permissions.
- Perform basic IAM security administration.
- Use PowerShell to manage Active Directory users and groups.
- Document configuration and test results with screenshots.

## Lab environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Server OS | Windows Server 2022 Standard Evaluation |
| Server hostname | `FNT-DC01` |
| Domain | `fntbank.local` |
| NetBIOS domain name | `FNTBANK` |
| Domain controller IPv4 | `192.168.192.10/24` |
| Default gateway | `192.168.192.2` |
| Preferred DNS server | `192.168.192.10` |
| AD forest/domain functional level | Windows Server 2016 |
| Client | Windows 11 x64 |

## Project status

### Completed

- Installed Windows Server 2022 in VMware Workstation and configured the server's static IPv4 address and DNS.
- Installed AD DS and promoted `FNT-DC01` as the first domain controller in the `fntbank.local` forest.
- Created the `BankShares` shared folder with Finance, IT, and Management department folders.
- Created department test users and documented the confirmed department access tests.
- Configured the domain password and account lockout policies. Corrected GPO precedence and verified the effective domain settings with PowerShell.
- Created and linked `FNTBANK-Workstation-Restrictions` to the `Workstations` OU. Verified that the GPO was applied to the Windows 11 client. A direct removable-storage behavior test remains open.
- Completed IAM security administration tests, including account disable/enable, password reset, account lockout verification, security-group removal, and an access-denied test.
- Completed PowerShell administration exercises, including creating and verifying users, managing group membership, and inspecting group scope and category.
- Added screenshot evidence for Group Policy, IAM security administration, and PowerShell administration.

### Remaining validation

- Perform and document a direct removable-storage write test on the Windows 11 client.
- Review whether additional screenshots are needed for the network, Active Directory setup, and department share-permission sections.
- Complete a final consistency and presentation review of all documentation.

## Repository structure

```text
first-national-bank-iam-lab/
├── README.md
├── documentation/
│   ├── network-configuration.md
│   ├── active-directory-setup.md
│   ├── user-and-group-management.md
│   ├── group-policy.md
│   ├── iam-security-administration.md
│   └── powershell-administration.md
└── screenshots/
    ├── group-policy/
    ├── iam-security-administration/
    └── powershell/
```

## Evidence folders

- [Group Policy screenshots](screenshots/group-policy/)
- [IAM security administration screenshots](screenshots/iam-security-administration/)
- [PowerShell administration screenshots](screenshots/powershell/)

The screenshots document configuration and observed results from the virtual lab. Any behavior that has not been directly tested is identified as pending in the relevant documentation.

## Skills demonstrated

- Windows Server 2022 administration
- Active Directory Domain Services
- DNS and IPv4 fundamentals
- User, group, and organizational unit administration
- File-share access testing
- Group Policy configuration and verification
- Account security and IAM administration
- PowerShell fundamentals for Active Directory
- Technical documentation and troubleshooting

## Interview preparation

This is a guided hands-on learning project. Be prepared to explain the lab environment, the purpose of each configuration, the commands used, what each screenshot verifies, and which tests remain incomplete. Describe the work as lab experience rather than professional production experience.

## Disclaimer

This is a personal learning project using a fictional organization and a virtual lab. It is not affiliated with, endorsed by, or connected to any real financial institution.
