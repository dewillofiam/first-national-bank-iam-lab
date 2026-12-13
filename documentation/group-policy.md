# Group Policy Configuration

This document describes the Group Policy settings configured in the First National Bank lab and how I checked that they were applied.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| Domain controller | `FNT-DC01` |
| Windows client | Windows 11 x64 |
| Workstation OU | `Workstations` |

## Group Policy objects

The lab uses these Group Policy Objects:

- `Default Domain Policy`
- `FNTBANK-Domain-Password-Policy`
- `FNTBANK-Workstation-Restrictions`

The domain password policy GPO is linked to `fntbank.local`. The workstation restrictions GPO is linked to the `Workstations` OU.

## Password and account lockout settings

The `FNTBANK-Domain-Password-Policy` GPO was configured with the following settings:

| Policy | Setting |
|---|---:|
| Minimum password length | 12 characters |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Password history | 10 passwords |
| Password complexity | Enabled |
| Reversible encryption | Disabled |
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset lockout counter after | 15 minutes |

### Fixing the policy order

During the account lockout exercise, I found that the effective domain lockout threshold was still set to 0 even though the custom GPO contained a threshold of five attempts.

I checked the link order in Group Policy Management. The Default Domain Policy was taking precedence over the custom policy. I changed the link order so that `FNTBANK-Domain-Password-Policy` had order 1.

After refreshing the policy, I checked the effective settings with:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

The returned values included a lockout threshold of 5, a lockout duration of 15 minutes, and a lockout observation window of 15 minutes. The password settings also matched the values listed above.

## Workstation restrictions

I created the `FNTBANK-Workstation-Restrictions` GPO and linked it to the `Workstations` OU.

The configured setting was:

**Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access > Removable Disks: Deny write access**

The setting was enabled in the Group Policy editor.

## Checking the Windows 11 client

I moved the `WIN-11PRO` computer account into the `Workstations` OU and refreshed policy from the client:

```cmd
gpupdate /force
```

The command reported that the computer and user policy updates completed successfully.

I then checked the applied computer policies:

```cmd
gpresult /r /scope computer
```

The output listed the following applied GPOs:

- `FNTBANK-Workstation-Restrictions`
- `Default Domain Policy`
- `FNTBANK-Domain-Password-Policy`

This confirms that the Windows 11 computer received the workstation restrictions policy. The removable disk setting was configured and its GPO application was verified. I did not perform a separate write test using removable storage.

## Screenshots

The [Group Policy screenshots](../screenshots/group-policy/) show the custom GPO, password settings, and account lockout settings.

## Lab note

These settings were configured in a private virtual lab. They have not been tested as a production security policy.