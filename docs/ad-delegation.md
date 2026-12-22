# Delegating Active Directory permissions to CampusVDI Connector

The connector runs under a **dedicated domain account** — a gMSA (recommended) or a classic service account — and has
only the permissions described below. **No Domain Admin rights**, no Account Operators and no membership in any other
privileged group.

**In short:** the portal knows the OUs where it creates accounts, the groups in the profiles, the cleanup policies and
the account the connector runs as. So it generates the delegation script with the values of your installation:
**Connectory → click the connector → Uprawnienia w AD → Pobierz skrypt** (Connectors → AD permissions → Download
script; the same card is in the setup wizard, step *Connector AD*). You run it on a domain controller in three
steps: preview, apply, test (§3.2).

`prepare-ad.ps1` (step 1 of the [deployment guide](deployment-guide.md)) creates the role groups and the service
account and, if you agree, grants the rights on the students' OU (step `delegate`, the same rules as below). Rights on
groups, further OUs and cleanup always come from the portal's script or the scripts in this document.

## 1. What the connector does in AD and what it needs

| Operation (contract job) | Where | Required right |
|---|---|---|
| `user.create`, `user.delete` | student OU (and child OUs) | Create/Delete Child — class `user` |
| `user.setPassword` (initial password, reset) | accounts in the OU | extended right **Reset Password** (`User-Force-Change-Password`) |
| `user.setPassword` — force change at next sign-in | accounts in the OU | write `pwdLastSet` |
| `user.enable`, `user.disable` | accounts in the OU | write `userAccountControl` |
| `user.unlock` | accounts in the OU | write `lockoutTime` |
| `user.setExpiration` | accounts in the OU | write `accountExpires` |
| `user.create`, `user.update` | accounts in the OU | write `sAMAccountName`, `userPrincipalName`, `givenName`, `sn`, `displayName`, `description`, `mail` and RFC 2307: `uidNumber`, `gidNumber`, `unixHomeDirectory` ([uid-gid.md](uid-gid.md)) |
| `user.addGroup`, `user.removeGroup` | **the named groups** (from provisioning profiles) | write the `member` attribute |
| `user.find`, `auth.validate`, `directory.info` | domain | read — default rights of *Authenticated Users*; signing in to the portal is a bind with the student's or lecturer's own account |
| `directory.inventory` | OUs in `Inventory:SearchBases` + **every domain controller** (`lastLogon`) | **read only** — the default rights of *Authenticated Users* cover every attribute read; the connector must reach every DC (389 or 636). The heartbeat reports `inventory.read` per search base |
| `user.inspect` (cleanup) | policy search bases + every DC | **read only** — like the inventory |
| `user.modify` — close and restore | accounts in the search bases of **enabled** cleanup policies | write `userAccountControl`, `description`; optionally `msExchHideFromAddressLists` (only with the Exchange schema) |
| `user.move` — move a closed account | policy search base → target OU | *Delete Child* (`user`) in the search base, *Create Child* (`user`) in the target OU |
| `user.deleteObject` — delete after the data stage (policy option) | policy search bases | *Delete Child* (`user`) |

The connector needs no domain-level rights, no rights on objects outside the student OUs, on GPOs, on computer
accounts or on groups other than those named in the profiles. The connector account **cannot** sign in to the portal
(refused by `auth.validate`).

### 1.1 Where the portal takes the script's values from

| List in the script | Parameter | Source in the portal |
|---|---|---|
| OUs for new accounts | `-OrganizationalUnit` | **Ustawienia → Zakładanie kont → Domyślna OU nowych kont** (Settings → Account creation → default OU, `Accounts:OrganizationalUnitDn`) and the **target OU** of every profile (**Kursy → Profile provisioningu**) |
| OUs of taken-over accounts | `-OrganizationalUnit` | OUs and containers (e.g. `CN=Users`) of accounts taken over on **Konta → Konta w AD** (Accounts → Accounts in AD). The rights cover the whole OU, including accounts not taken over; accounts protected by AD (`adminCount = 1`) do not inherit them |
| Groups | `-Group` | fixed and allowed additional groups of all provisioning profiles |
| Cleanup OUs | `-CleanupOrganizationalUnit` | search bases of **enabled** policies (**Porządkowanie kont → Polityki**, Account cleanup → Policies) |
| Moving / deleting accounts | `-CleanupDelete` | an enabled policy moves closed accounts or deletes them after the data stage |
| OU for closed accounts | `-CleanupMoveTarget` | target OU of enabled policies |
| Address lists | `-HideFromAddressLists` | an enabled policy hides closed accounts |
| Connector account | `-Account` | the account the connector reports at registration and in the heartbeat (`EXAMPLE\gmsa-cvdi$`); without a registered connector `gmsa-cvdi$` with a warning |
| Inventory (information only) | — | `Inventory:SearchBases` — no delegation, read access is enough |

These are the same lists the portal sends the connector in the heartbeat for checking (§4), so the script grants
exactly what the connector verifies afterwards. With no OU (neither default nor in a profile) and no cleanup policy
there is nothing to delegate: the card shows which setting to fill in and the portal does not issue a script
(`409 delegation_targets_missing`).

## 2. Choosing the account

| | **gMSA** (recommended) | **Classic service account** |
|---|---|---|
| Example | `EXAMPLE\gmsa-cvdi$` | `EXAMPLE\svc-campusvdi-conn` |
| Password | managed by AD (rotated every 30 days), nobody knows it | you set it, it does not expire; you give it to the installer |
| Requirements | KDS root key in the domain; the connector host may retrieve the password | *Log on as a service* (granted by the MSI) |
| MSI installation | `SERVICEUSER="EXAMPLE\gmsa-cvdi$"` | `SERVICEUSER="EXAMPLE\svc-campusvdi-conn" SERVICEPASSWORD="…"` |
| Several connectors (HA) | all hosts in `PrincipalsAllowedToRetrieveManagedPassword` | the same account on every host |

LocalSystem (the computer account) is **not supported**: the delegation would go to the machine account, and AD
auditing could not tell the connector from other services on the server.

## 3. Procedure

Requirements: Windows PowerShell 5.1 with the **ActiveDirectory** module (RSAT) — a domain controller or a server with
`Install-WindowsFeature RSAT-AD-PowerShell`. Run the scripts **as a domain administrator** or with an account that may
change permissions (*Modify permissions*) on the OUs and groups concerned — only such an account can delegate. You do
this once and repeat it after changing OUs, groups or policies.

### 3.1 Creating the account

**Recommended:** `prepare-ad.ps1`, step `account` ([deployment-guide.md](deployment-guide.md) §2). It creates a gMSA
(or, with `-AccountType ServiceAccount`, a classic account) and leaves an existing account as it is.

**Alternative:** the scripts shipped in the connector MSI:

| Where | What |
|---|---|
| `%ProgramFiles%\CampusVDI\Connector\Tools` (after installing the MSI) | `New-CampusVdiServiceAccount.ps1`, `Grant-CampusVdiDelegation.ps1`, `Test-CampusVdiDelegation.ps1`, `CampusVdiDelegation.psm1`, `New-CampusVdiScriptManifest.ps1` |
| `%ProgramFiles%\CampusVDI\Connector\Tools\Catalog` | sample helpdesk scripts (unsigned templates, the connector does not run them — [connector-install.md](connector-install.md) §8) |
| portal: **Connectory → Uprawnienia w AD → Pobierz skrypt** | standalone `CampusVdi-Delegacja-AD.ps1` for a domain controller without the connector (§3.2) |

The service account must exist **before** the MSI is installed (the installer needs `SERVICEUSER`). Extract the
account script from the MSI without installing — an administrative installation only unpacks the files:

```powershell
msiexec /a campusvdi-connector-<version>-win-x64.msi /qn TARGETDIR=C:\Temp\cvdi-msi
cd 'C:\Temp\cvdi-msi\PFiles64\CampusVDI\Connector\Tools'   # exact path: Get-ChildItem C:\Temp\cvdi-msi -Recurse -Filter New-CampusVdiServiceAccount.ps1
```

On a server with RSAT, as a domain administrator:

```powershell
# gMSA — the hosts that will run the connector
.\New-CampusVdiServiceAccount.ps1 -Type Gmsa -Name gmsa-cvdi -ConnectorHost SRV-CONN01

# or a classic service account (you type the password at a prompt, never on the command line)
.\New-CampusVdiServiceAccount.ps1 -Type ServiceAccount -Name svc-campusvdi-conn -Path 'OU=Service,DC=example,DC=edu'
```

For a gMSA a missing KDS root key stops the script with instructions (`Add-KdsRootKey -EffectiveImmediately`; the key
becomes usable after replication, up to 10 hours). Then **on every connector host**:

```powershell
Install-ADServiceAccount gmsa-cvdi$
Test-ADServiceAccount gmsa-cvdi$   # must return True
```

For a classic service account, deny interactive and RDP sign-in (GPO: *Deny log on locally*, *Deny log on through
Remote Desktop Services*).

The order is up to you: delegate before installing the connector (the script then uses the name `gmsa-cvdi$`) or
after it — then the portal writes into the script the account the connector reported. The second order protects you
from a typo in the account name.

### 3.2 Delegation with the script from the portal (recommended)

1. In the portal open **Connectory**, click the connector and scroll to **Uprawnienia w AD** (in the wizard: step
   *Connector AD*). The card shows the connector account and the lists of OUs and groups with their source (setting,
   profile, policy) and why each list is needed. If you see a warning about a missing setting, fill it in first.
2. Click **Pobierz skrypt** to get `CampusVdi-Delegacja-AD.ps1`. The file is self-contained: it holds the values of
   your installation and the rule definitions, so you need nothing else. The download is audited
   (`connector.delegation.download`).
3. Copy the file to a domain controller (or a server with RSAT), sign in with an account allowed to change
   permissions, open Windows PowerShell 5.1 as administrator and go to the folder with the file. Remove the
   "downloaded from the internet" mark:
   ```powershell
   Unblock-File .\CampusVdi-Delegacja-AD.ps1
   ```
4. Run the **preview** — the script shows every rule to add and changes nothing (`What if: …`):
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\CampusVdi-Delegacja-AD.ps1
   ```
5. If the list is right, **apply** the rules:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\CampusVdi-Delegacja-AD.ps1 -Apply
   ```
   Existing rules are skipped, so you can run the script repeatedly.
6. **Test** — every rule shows `[OK]`, exit code 0:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\CampusVdi-Delegacja-AD.ps1 -Test
   ```
7. Back in **Connectory**: after the next heartbeat (within 60 s) the delegation check shows the state verified by the
   connector with its own account.

Extra parameters: `-Account 'EXAMPLE\account'` — another account than the one the portal wrote (e.g. when the portal
does not know the connector account yet and the card says so); `-Server dc01.example.edu` — the domain controller to
write to.

`-ExecutionPolicy Bypass` applies to that one PowerShell process only. If Group Policy enforces `AllSigned`
(`Get-ExecutionPolicy -List`: `MachinePolicy` or `UserPolicy` = `AllSigned`), the parameter has no effect — sign the
file with a code-signing certificate (`Set-AuthenticodeSignature`) or use the scripts from `Tools` (§3.3) signed by the
university.

**After every change** of the OU settings, the groups or OUs in profiles or the cleanup policies, download the script
again and repeat steps 4–6. The script holds the values from the moment of download (shown in the output header).

### 3.3 Delegation with the scripts installed with the connector

On a connector host with RSAT (`Install-WindowsFeature RSAT-AD-PowerShell`) the scripts are already in
`%ProgramFiles%\CampusVDI\Connector\Tools`. **Kopiuj polecenie** (Copy command) on the card copies the ready call with
your values, and the section for the connector host also gives the test command. Run them in Windows PowerShell 5.1 as
administrator, with an account allowed to change permissions on the OUs (e.g. `runas /user:EXAMPLE\adm-jdoe
powershell.exe`). Example:

```powershell
& "$env:ProgramFiles\CampusVDI\Connector\Tools\Grant-CampusVdiDelegation.ps1" -Account 'EXAMPLE\gmsa-cvdi$' `
    -OrganizationalUnit 'OU=VDI-Students,DC=example,DC=edu' `
    -Group 'CN=GG-VDI-Lab,OU=Groups,DC=example,DC=edu', 'CN=GG-VDI-GPU,OU=Groups,DC=example,DC=edu' `
    -WhatIf   # preview; without -WhatIf it writes
```

- `-OrganizationalUnit`: the default student OU (`Accounts:OrganizationalUnitDn`) and the OUs named in profiles.
- `-Group`: all groups from the profiles (fixed and allowed additional) — **Kursy → Profile provisioningu**.
- The script is **idempotent**: it skips existing rules, so after adding an OU or group to a profile run it again with
  the full list.
- Rules (ACEs) on the OU:
  - *Create Child* + *Delete Child* for class `user` — this OU and child OUs;
  - *Reset Password* — inherited by `user` objects;
  - *Write Property* for the attributes in §1 — inherited by `user` objects (RFC 2307 attributes are skipped with a
    warning if the schema lacks them).
- On groups: *Write Property* `member` (that object only).
- GUIDs of classes, attributes and the extended right are read from the forest schema and configuration, not
  hard-coded.

The portal's script, `Grant-CampusVdiDelegation.ps1` and `Test-CampusVdiDelegation.ps1` use the same functions of
`CampusVdiDelegation.psm1`, so they grant and check identical rules.

### 3.3a Common problems

**"Security warning … Run once" for every file** means the files carry the "downloaded from the internet" mark (Mark
of the Web, `Zone.Identifier` stream) — usually after copying from a downloaded archive. Files installed by the MSI
do not have it. Remove it once for the whole folder:

```powershell
Get-ChildItem 'C:\path\to\scripts' -Recurse -File | Unblock-File
```

**"Access is denied" / `ADProvider:SetSecurityDescriptor:AccessDenied`** means the account running the script lacks
**WriteDacl** ("Modify permissions") on the OU or group. The script checks this before writing (the attribute
`allowedAttributesEffective` contains `nTSecurityDescriptor` only with that right): it lists the objects without the
right and ends without any change (exit code 1). The preview then shows the plan with a warning. If access is still
denied while writing one object, the script says plainly that nothing changed for that object and continues with the
rest. Run it again as a domain administrator, or with an account delegated "Modify permissions" on those OUs and
groups, in an elevated PowerShell (`runas /user:EXAMPLE\adm-jdoe powershell.exe`).

### 3.4 Verification

```powershell
& "$env:ProgramFiles\CampusVDI\Connector\Tools\Test-CampusVdiDelegation.ps1" -Account 'EXAMPLE\gmsa-cvdi$' -OrganizationalUnit 'OU=VDI-Students,DC=example,DC=edu' -Group 'CN=GG-VDI-Lab,OU=Groups,DC=example,DC=edu'
```

or `CampusVdi-Delegacja-AD.ps1 -Test`. Result: `[OK]` / `[BRAK]` (missing) for every rule and a warning when the
account belongs to a privileged group (checked by SID: Domain Admins, Enterprise Admins, Administrators, Account
Operators — so it also works with localized group names). Exit code 0 = complete.

### 3.5 Cleanup mode

Account cleanup works on **existing** accounts (e.g. `OU=Students`, `OU=Alumni`), outside the OU where the portal
creates accounts. Grant **only** what the actions of the enabled policies need — without it the university works
read-only (reports, dry runs), and an approved campaign ends with `access_denied` errors.

The portal's script (§3.2) adds these rules by itself when you enable a policy — download it again after enabling or
changing a policy. By hand, with the scripts in `%ProgramFiles%\CampusVDI\Connector\Tools`:

```powershell
# closing = disable + description (minimum)
.\Grant-CampusVdiDelegation.ps1 -Account 'gmsa-cvdi$' -CleanupOrganizationalUnit 'OU=Alumni,DC=example,DC=edu' -WhatIf
# + moving to the closed-accounts OU (or deleting accounts after retention): Delete Child in the base, Create Child in the target
.\Grant-CampusVdiDelegation.ps1 -Account 'gmsa-cvdi$' -CleanupOrganizationalUnit 'OU=Alumni,DC=example,DC=edu' `
    -CleanupDelete -CleanupMoveTarget 'OU=Closed,DC=example,DC=edu' -WhatIf
# + hiding from address lists (only with the Exchange schema; without it the rule is skipped with a warning)
.\Grant-CampusVdiDelegation.ps1 -Account 'gmsa-cvdi$' -CleanupOrganizationalUnit 'OU=Alumni,DC=example,DC=edu' -HideFromAddressLists
.\Test-CampusVdiDelegation.ps1  -Account 'gmsa-cvdi$' -CleanupOrganizationalUnit 'OU=Alumni,DC=example,DC=edu' -CleanupDelete `
    -CleanupMoveTarget 'OU=Closed,DC=example,DC=edu'
```

| Parameter | Rule (ACE) |
|---|---|
| `-CleanupOrganizationalUnit` | *Write Property* `userAccountControl`, `description` — inherited by `user` objects |
| `-HideFromAddressLists` | additionally *Write Property* `msExchHideFromAddressLists` |
| `-CleanupDelete` | *Delete Child* (`user`) — this OU and child OUs (moving out of the OU, deleting the account after the data stage) |
| `-CleanupMoveTarget` | *Create Child* (`user`) — this OU |

The scripts are idempotent and support `-WhatIf`. Privileged accounts (`adminCount = 1`) are never changed anyway — AD
overwrites their ACL from AdminSDHolder, and the portal and the connector refuse them.

### 3.6 File server (storage usage and data stage)

The storage-usage report (`StorageUsage:Provider = WindowsFileServer`) and archiving folders (`Cleanup:ArchiveRoot`)
need rights outside AD: the connector account in **Backup Operators** on the file server and allow-lists of folders on
the connector host ([connector-install.md](connector-install.md) §9.2 and §10.1). When these settings are filled in,
the **Uprawnienia w AD** card and the portal's script print ready commands with your paths — the script does not run
them, because they act on other servers. The group is added by SID (`S-1-5-32-551`), so the command also works on
localized Windows.

## 4. Continuous verification — the connector heartbeat

Every 60 s the connector sends a heartbeat with the result of checks made **with its own account** (effective rights,
not just the presence of rules). The portal sends the targets: the default OU, the profile OUs, all profile groups, the
inventory bases and the targets of enabled cleanup policies — the same lists as in the script from §3.2.

| Check | Target | Source |
|---|---|---|
| `directory.read` | domain | bind + read RootDSE |
| `ou.createUser` | every OU | `allowedChildClassesEffective` contains `user` |
| `ou.resetPassword` | every OU | the OU's DACL: an inherited *Reset Password* rule for the account's token; otherwise the DACL of an existing account in the OU (e.g. rights from the `user` class default descriptor) |
| `group.writeMember` | every group | `allowedAttributesEffective` contains `member` |
| `cleanup.writeUser` | search bases of enabled cleanup policies | `allowedAttributesEffective` of an account in the base contains `userAccountControl`, `description` |
| `cleanup.deleteUser` | bases of policies that move or delete accounts | the OU's DACL: *Delete Child* (`user`) |
| `cleanup.moveTarget` | target OUs of policies | `allowedChildClassesEffective` contains `user` |
| `schema.msExchHideFromAddressLists` | schema | the attribute exists (Exchange); missing = hiding is disabled in the portal |

A missing right appears in **Connectory** as a warning (`ok: false` with a description) — below it is the
**Uprawnienia w AD** card with the script that fixes it. The `ou.resetPassword` check considers allow rules only — a
manually set *Deny* rule is detected only at the first `user.setPassword` (`access_denied`).

## 5. API

| Method | Description |
|---|---|
| `GET /api/v1/connectors/delegation?connectorId=` | the delegation plan: account (`accountFromConnector`), lists with their sources, missing settings, `Grant-…`/`Test-…` commands for the scripts in `Tools`, steps for the file server. Without `connectorId` — the most recently seen connector with an account, or `gmsa-cvdi$` |
| `GET /api/v1/connectors/delegation/script?connectorId=` | the file `CampusVdi-Delegacja-AD.ps1` (UTF-8 with BOM, CRLF, `Cache-Control: no-store`); audit entry `connector.delegation.download`; `409 delegation_targets_missing` when there is nothing to delegate; `404 connector_not_found` for an unknown connector or an agent of another kind |

Both need the `connectors.manage` permission. Values in the script are single-quoted with quote characters doubled
(including typographic quotes), so a DN with an escaped comma (`\,`) or an apostrophe cannot change the script's
syntax. The account reported by the connector goes into the script only in the form `DOMAIN\name` — otherwise the
portal proposes `gmsa-cvdi$`.

## 6. Changes and rollback

- **New group or OU in a profile, new cleanup policy** → download the script from the portal again (or run
  `Grant-CampusVdiDelegation.ps1` with the full list); the heartbeat shows the result.
- **Retiring the connector:** delete the account (`Remove-ADServiceAccount` / `Remove-ADUser`) — the ACEs with its SID
  stop working; remove them in *Active Directory Users and Computers → Security → Advanced*.
- **Changing the password of a classic service account:** the password in AD + the service credentials
  (`sc.exe config CampusVdiConnector password= …` or an MSI repair); the connector's identity towards the portal
  (certificate) does not change.

## 7. The portal's LDAP account (provider `Ldap`)

Test environments with direct LDAPS (`Directory:Provider = Ldap`) use the account `Ldap:ServiceAccountDn` with the
**same scope** — the delegation scripts also accept an ordinary user account (`-Account svc-campusvdi`). With the
portal's script, pass it with `-Account`.
