# Group Policy Configuration and Verification

This document records the Group Policy work completed in the First National Bank IAM training lab.

## Lab environment

| Item | Value |
|---|---|
| Domain | `fntbank.local` |
| NetBIOS domain | `FNTBANK` |
| Domain controller | `FNT-DC01.fntbank.local` |
| Client | Windows 11 x64 |
| Workstation OU | `Workstations` |

## Group Policy objects

The domain contains the following Group Policy Objects relevant to this lab:

- `Default Domain Policy`
- `FNTBANK-Domain-Password-Policy`
- `FNTBANK-Workstation-Restrictions`

The `FNTBANK-Workstation-Restrictions` GPO is linked to the `Workstations` organizational unit.

## Workstation restriction configured

The following setting was configured in the workstation restrictions GPO:

**Path**

`Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access`

**Policy**

`Removable Disks: Deny write access`

**Configured state:** Enabled

This setting is intended to prevent users on computers receiving this policy from writing to removable disks. The configuration was inspected in Group Policy Management Editor.

## Client-side policy refresh and verification

On the Windows 11 client, an elevated Command Prompt was used to refresh policy:

```cmd
gpupdate /force
```

The command reported that both Computer Policy and User Policy updates completed successfully.

The applied computer policies were then checked with:

```cmd
gpresult /r /scope computer
```

The client output identified the policy source as `FNT-DC01.fntbank.local` and listed these applied GPOs:

- `FNTBANK-Workstation-Restrictions`
- `Default Domain Policy`
- `FNTBANK-Domain-Password-Policy`

This confirms that the Windows 11 computer is receiving the workstation restrictions GPO and the two domain policies.

## Validation status

- [x] Workstation restrictions GPO linked to the Workstations OU.
- [x] Removable disk write restriction configured as Enabled.
- [x] Client policy refresh completed successfully.
- [x] `gpresult` confirms the workstation GPO is applied.
- [ ] Perform a direct removable-storage write test on the Windows 11 client and record the result.

The direct behavior test is intentionally left open. A successful policy refresh and an applied-GPO listing confirm policy delivery, but do not by themselves prove the removable-storage restriction's behavior on a physical or virtual removable drive.

## Evidence to add

Add the original lab screenshots showing:
- The GPO link on the Workstations OU.
- The enabled `Removable Disks: Deny write access` setting.
- The successful `gpupdate /force` result.
- The `gpresult /r /scope computer` output showing the applied GPOs.
- The direct removable-storage write test after it is performed.

## Security note

This is a fictional training domain. Do not publish real credentials, recovery keys, personal data, or production configuration details.
