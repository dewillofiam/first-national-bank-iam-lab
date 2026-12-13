# Network Configuration

This document records the IPv4 and DNS settings used by the Windows Server 2022 domain controller in the First National Bank lab.

## Domain controller settings

| Setting | Value |
|---|---|
| Computer name | `FNT-DC01` |
| Active Directory domain | `fntbank.local` |
| IPv4 address | `192.168.192.10` |
| Prefix length | `/24` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.192.2` |
| Preferred DNS server | `192.168.192.10` |
| Network interface | `Ethernet0` |

## Why the settings were used

The domain controller uses a static IPv4 address so that domain clients can consistently find it. The `/24` prefix corresponds to the subnet mask `255.255.255.0`.

The configured default gateway is `192.168.192.2`. The preferred DNS server points to the domain controller itself because it hosts DNS for the Active Directory domain. Domain clients need to use the lab's DNS server to locate domain controllers and other AD services.

## PowerShell configuration commands

These are the commands used for the network configuration. Run PowerShell as Administrator and confirm that the interface name and network values match your VMware network before using them.

Set the static IPv4 address:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress "192.168.192.10" -PrefixLength 24 -DefaultGateway "192.168.192.2"
```

Set the preferred DNS server:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses "192.168.192.10"
```

Display the current network configuration:

```powershell
ipconfig /all
```

Check the domain controller information:

```powershell
Get-ADDomainController -Identity $env:COMPUTERNAME
```

## Verification

The lab checks showed:

- IPv4 address: `192.168.192.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.192.2`
- DNS server: `192.168.192.10`
- Domain controller: `FNT-DC01.fntbank.local`

## Lab note

The gateway address comes from the VMware virtual network used for this lab. If the virtual network changes, check its subnet and gateway before reusing these commands. These values are for this lab and should not be copied into a different network without checking its configuration.