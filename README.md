# First National Bank IAM Lab

This project is a Windows Server and Active Directory lab built in VMware Workstation. I used a fictional bank environment to practice setting up a domain, managing users and groups, configuring Group Policy, testing folder access, and carrying out basic account administration with PowerShell.

The lab uses Windows Server 2022 and a Windows 11 client. The screenshots and notes show the configuration and tests completed in the virtual environment.

## Lab environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Server | Windows Server 2022 Standard Evaluation |
| Domain controller | `FNT-DC01` |
| Domain | `fntbank.local` |
| NetBIOS name | `FNTBANK` |
| Server IPv4 address | `192.168.192.10/24` |
| Default gateway | `192.168.192.2` |
| DNS server | `192.168.192.10` |
| Client | Windows 11 x64 |

## What I worked on

- Set up Windows Server 2022 as the domain controller for a new Active Directory forest.
- Configured the server's static IPv4 address and DNS.
- Created department organizational units, user accounts, and security groups.
- Joined a Windows 11 computer to the `fntbank.local` domain.
- Created Finance, IT, and Management folders under the `BankShares` share.
- Set folder permissions and tested access with department accounts.
- Configured domain password and account lockout policies.
- Created a workstation restrictions GPO and confirmed that it was applied to the Windows 11 client.
- Tested account lockout, password reset, account enable and disable, and removal from a security group.
- Used PowerShell to create users, manage group membership, and check account and group information.

## Project evidence

The screenshots are organized by task:

- [Active Directory setup](screenshots/active-directory-setup/)
- [User and group management](screenshots/user-and-group-management/)
- [Group Policy](screenshots/group-policy/)
- [IAM security administration](screenshots/iam-security-administration/)
- [PowerShell administration](screenshots/powershell/)

## Documentation

- [Network configuration](documentation/network-configuration.md)
- [Active Directory setup](documentation/active-directory-setup.md)
- [User and group management](documentation/user-and-group-management.md)
- [Group Policy](documentation/group-policy.md)
- [IAM security administration](documentation/iam-security-administration.md)
- [PowerShell administration](documentation/powershell-administration.md)

## Skills practiced

- Windows Server 2022
- Active Directory Domain Services
- DNS and IPv4 configuration
- Organizational units, users, and security groups
- Shared folder permissions
- Group Policy configuration and verification
- Account lockout and password administration
- PowerShell for Active Directory

## About this lab

First National Bank is a fictional organization created for this project. All accounts and settings belong to a private virtual lab. This project is for learning and demonstration. It is not a production banking environment and is not connected to a real financial institution.