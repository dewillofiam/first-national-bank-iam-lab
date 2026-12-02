# Network Configuration

This document records the IPv4 and DNS configuration used by the Windows Server 2022 domain controller in the First National Bank IAM training lab.

## Domain controller details

| Setting | Value |
|---|---|
| Computer name | `FNT-DC01` |
| Active Directory domain | `fntbank.local` |
| IPv4 address | `192.168.192.10` |
| Subnet prefix | `/24` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.192.2` |
| Preferred DNS server | `192.168.192.10` |
| Network interface | `Ethernet0` |

## Why these settings matter

### Static IPv4 address

The domain controller uses the static address `192.168.192.10`. A predictable address is important because client computers and domain services need to consistently locate the server.

### Subnet mask

The `/24` prefix is equivalent to the subnet mask `255.255.255.0`. It identifies the network and host portions of the IPv4 address.

### Default gateway

The configured gateway is `192.168.192.2`. The gateway is used when the server needs to communicate with destinations outside its local subnet.

### DNS

The preferred DNS server is set to the domain controller's own address, `192.168.192.10`. The server hosts DNS for the Active Directory domain. Domain members should use the domain's DNS server so they can locate domain controllers and related AD services.

## PowerShell commands used

The following commands illustrate the configuration and verification steps. Run PowerShell as Administrator.

Set the static IPv4 address (use the interface name and network values that match your VMware network):

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress "192.168.192.10" -PrefixLength 24 -DefaultGateway "192.168.192.2"
```

Set the preferred DNS server:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses "192.168.192.10"
```

Display the current IP configuration:

```powershell
ipconfig /all
```

Inspect the domain controller's Active Directory information:

```powershell
Get-ADDomainController -Identity $env:COMPUTERNAME
```

## Verification notes

The lab screenshots showed the following:

- `ipconfig /all` reported IPv4 address `192.168.192.10`, subnet mask `255.255.255.0`, gateway `192.168.192.2`, and DNS server `192.168.192.10`.
- The domain controller information showed the host name `FNT-DC01.fntbank.local` and IPv4 address `192.168.192.10`.

## Lab notes

The VMware virtual network supplies the gateway address used in this lab. If the virtual network is changed, verify its subnet and gateway before reusing these commands. Do not assume these addresses will work on a different VMware network or on a production network.

This is a fictional training environment. Never publish passwords, recovery keys, or real organizational or customer information.
