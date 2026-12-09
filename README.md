# First National Bank IAM Lab

A hands-on Identity and Access Management (IAM) lab built with VMware Workstation and Windows Server 2022. The project documents the setup of an Active Directory domain, DNS, user and group administration, Group Policy, and access-control testing.

> **Lab environment only:** “First National Bank” is a fictional training environment. Do not use real customer information, production credentials, or sensitive data in this repository.

## Project goals

- Deploy a Windows Server domain controller in VMware.
- Configure a static IPv4 address and DNS.
- Install and configure Active Directory Domain Services (AD DS).
- Create and organize users, groups, and organizational units.
- Apply Group Policy settings, including account lockout controls.
- Join a Windows client to the domain.
- Test authentication, access permissions, and basic troubleshooting.
- Document the work with screenshots and PowerShell examples.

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

## Current progress

### Completed

- Installed Windows Server 2022 in VMware Workstation.
- Configured the server's static IPv4 address.
- Set the server to use its own IP address for DNS.
- Installed the AD DS role and promoted the server as the first domain controller in a new forest.
- Created the `fntbank.local` domain.
- Verified the domain controller information using PowerShell.
- Created the `BankShares` shared folder with department folders for Finance, IT, and Management.
- Created department test users and tested access to department folders from the Windows 11 client. See `documentation/user-and-group-management.md`.
- Configured the domain password and account lockout policies. Corrected GPO precedence so `FNTBANK-Domain-Password-Policy` has link order 1, then verified the effective domain settings using `Get-ADDefaultDomainPasswordPolicy`.
- Created and linked `FNTBANK-Workstation-Restrictions` to the `Workstations` OU, enabled `Removable Disks: Deny write access`, and verified policy application on the Windows 11 client using `gpresult /r /scope computer`. Direct removable-storage behavior testing remains pending. See `documentation/group-policy.md`.
- Completed IAM security administration tests: disabled and re-enabled John Smith, reset his password, triggered and verified account lockout after five failed attempts under the effective domain policy, removed him from `IT Support`, and confirmed that access to the IT share folder was denied afterward. See `documentation/iam-security-administration.md`.
- Completed PowerShell administration exercises: created and verified Alex Morgan and Kevin Anderson, added Kevin to `IT Support`, verified the group's membership, and retrieved the group's Global scope and Security category. See `documentation/powershell-administration.md`.

### Remaining portfolio work

- Capture and organize the screenshots in the repository.
- Complete troubleshooting notes and publish any remaining scripts and evidence.
- Perform a final review of the repository and documentation.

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
│   ├── powershell-administration.md
│   └── troubleshooting.md
├── scripts/
│   └── README.md
└── screenshots/
    ├── server-configuration/
    ├── active-directory/
    ├── user-management/
    └── group-policy/
```

Folders and files will be added as each part of the lab is completed.

## Evidence and documentation

Screenshots will be added to show the actual configuration and test results. Sensitive information such as passwords, recovery keys, personal information, and private network details must be excluded or obscured before publishing.

## Skills demonstrated

- Windows Server administration
- Active Directory Domain Services
- DNS fundamentals
- IPv4 addressing and static network configuration
- IAM concepts and account administration
- Group Policy fundamentals
- PowerShell administration in a guided Active Directory lab
- Technical documentation and troubleshooting

## Disclaimer

This is a personal learning project using a fictional organization and a virtual lab. It is not affiliated with, endorsed by, or connected to any real financial institution.
