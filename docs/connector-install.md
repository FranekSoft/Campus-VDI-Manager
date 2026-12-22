# Installing CampusVDI Connector (MSI)

CampusVDI Connector is a Windows service in the university's domain. It connects **out** to the portal over HTTPS and
performs Active Directory operations on the portal's behalf; it also reads storage usage on a Windows file server and
runs approved PowerShell scripts. Nothing listens on the connector host.

Preparing the service account (gMSA or classic service account) and delegating permissions in AD:
[ad-delegation.md](ad-delegation.md). The delegation script with the values of your installation comes from the
portal (**Connectory → Uprawnienia w AD**, Connectors → AD permissions, §3.1).

## 1. Where to get the MSI

- **From the portal:** the installation bundle contains the MSI and the installer puts it into the package directory
  (`/opt/campusvdi/deploy/packages/ad-connector/win-x64/<version>/`). Download it from **Agenci** (Agents) or
  **Connectory → Instalator** (Connectors → Installer); this needs the `connectors.manage` permission (Admin). Before
  sending the file the portal computes its SHA-256 and compares it with the manifest; on a mismatch it refuses the
  download and records it in the audit log.
- **From the release:** `campusvdi-connector-<version>-win-x64.msi` is a release asset; its checksum is in
  `SHA256SUMS.txt`.

Check the checksum on the connector host:

```powershell
(Get-FileHash .\campusvdi-connector-<version>-win-x64.msi -Algorithm SHA256).Hash.ToLower()
```

The MSI is self-contained: it includes the .NET 10 runtime (about 30 MB), so the server needs no separately installed
and patched .NET runtime, and the connector runs exactly on the version it was tested with. Runtime fixes reach you
as a new MSI version (upgrade as in §4).

## 2. Requirements

- Windows Server 2016 or later, x64, member of the domain; installation with administrator rights.
- Outbound HTTPS 443 to the portal.
- A join code `CVDC1.…` from the portal (single use, valid 24 hours). The installer writes the first one to
  `/opt/campusvdi/connector-join-code.txt`; later ones come from **Connectory**.
- A service account — **one of**:
  - **gMSA** (recommended): `EXAMPLE\gmsa-cvdi$`, installed on the host (`Install-ADServiceAccount gmsa-cvdi$`,
    `Test-ADServiceAccount gmsa-cvdi$` returns `True`); no password,
  - **classic service account**: `EXAMPLE\svc-campusvdi-conn` + password.

  LocalSystem, LocalService, NetworkService, `NT SERVICE\…` and local accounts are refused by the installer.
- Delegation in AD before the installation or right after registration (§3.1). Without it the connector works
  read-only: sign-in and reports work, creating accounts and changing groups fail with `access_denied`.

## 3. Silent installation

gMSA:

```powershell
msiexec /i campusvdi-connector-<version>-win-x64.msi /qn /l*v C:\Temp\cvdi-connector-install.log `
  SERVICEUSER="EXAMPLE\gmsa-cvdi$" JOINCODE="CVDC1.…"
```

Classic service account:

```powershell
msiexec /i campusvdi-connector-<version>-win-x64.msi /qn /l*v C:\Temp\cvdi-connector-install.log `
  SERVICEUSER="EXAMPLE\svc-campusvdi-conn" SERVICEPASSWORD="…" JOINCODE="CVDC1.…"
```

Optional `DOMAINCONTROLLER="dc01.example.edu"` pins a domain controller (otherwise the domain locator picks one).

| Property | Required | Description |
|---|---|---|
| `SERVICEUSER` | yes | `DOMAIN\account` or `DOMAIN\gmsa$` |
| `SERVICEPASSWORD` | for a classic account | hidden — not written to the installer log |
| `JOINCODE` | at the first installation | hidden; stored in `HKLM\SOFTWARE\CampusVDI\Connector\JoinCode` and removed by the service after registration |
| `DOMAINCONTROLLER` | no | stored in the registry (`DomainController`); omitted = unchanged |

The installer has no dialog: started without parameters it ends with a message about the missing `SERVICEUSER`.

### What the installer does

1. Copies the files to `C:\Program Files\CampusVDI\Connector`.
2. Runs a setup action (as SYSTEM, command line hidden in the log) that:
   - checks the account in AD (SID; built-in and non-domain accounts are refused),
   - grants the account **Log on as a service** (`SeServiceLogonRight`) — for a gMSA and a classic account alike,
   - sets the ACL of `%ProgramData%\CampusVDI\Connector` (SYSTEM and Administrators: full control; service account:
     modify; no inheritance from ProgramData) and of its `Scripts` subfolder (service account: read only — §8),
   - sets the ACL of `HKLM\SOFTWARE\CampusVDI\Connector` (SYSTEM and Administrators: full control; service account:
     read and write values) and stores `JoinCode`, `DomainController`, `ServiceAccount`.

   If this action fails, the installation is rolled back; the reason is in
   `%ProgramData%\CampusVDI\Connector\Logs\setup.log` (without the join code).
3. Registers the service `CampusVdiConnector` ("CampusVDI Connector") under the given account: automatic (delayed)
   start, restart after failure (60 s, counter reset after a day).
4. Registers the Event Log source `CampusVDI Connector` (Application log).
5. Copies the deployment scripts to `C:\Program Files\CampusVDI\Connector\Tools` (table below).
6. Starts the service — at the first start it registers with the portal using `JOINCODE`.

### Scripts in `Tools`

| File | Purpose |
|---|---|
| `Tools\New-CampusVdiServiceAccount.ps1` | service account (gMSA or classic) — an alternative to `prepare-ad.ps1`, [ad-delegation.md](ad-delegation.md) §3.1 |
| `Tools\Grant-CampusVdiDelegation.ps1`, `Tools\Test-CampusVdiDelegation.ps1`, `Tools\CampusVdiDelegation.psm1` | delegation in AD and its check (§3.1, [ad-delegation.md](ad-delegation.md) §3.3) |
| `Tools\New-CampusVdiScriptManifest.ps1` | signing helpdesk scripts and writing the manifest (§8) |
| `Tools\Catalog\` (`Unlock-StudentAccount.ps1`, `Get-StudentLockoutSource.ps1`, `manifest.json`, `README.md`) | **unsigned templates** of helpdesk scripts — the connector does not run them until you sign them (§8) |

`Tools` lives in Program Files: only administrators can write there, and an MSI upgrade replaces the files
(uninstalling removes them). Do not edit them in place — copy them if you want to change something.

To get a script before installing (e.g. `New-CampusVdiServiceAccount.ps1`), extract the MSI without installing:
`msiexec /a campusvdi-connector-<version>-win-x64.msi /qn TARGETDIR=C:\Temp\cvdi-msi`. Scripts copied from a
downloaded archive carry the "downloaded from the internet" mark (the "Run once" warning); remove it with
`Get-ChildItem <folder> -Recurse -File | Unblock-File`. Access denied while writing the delegation:
[ad-delegation.md](ad-delegation.md) §3.3a.

### Check

```powershell
Get-Service CampusVdiConnector                                    # Running
(Get-CimInstance Win32_Service -Filter "Name='CampusVdiConnector'").StartName
Get-EventLog -LogName Application -Source "CampusVDI Connector" -Newest 20
Get-Content "$env:ProgramData\CampusVDI\Connector\Logs\*.log" -Tail 50
```

In the portal the connector is *Online* with the account type `gmsa` or `service`.

### 3.1 Permissions in AD

After registration the connector reports the account it runs as, and the portal knows the OU for new accounts, the
groups in the profiles and the cleanup policies. From these values it builds a delegation script:

1. In **Connectory**, click the connector and scroll to **Uprawnienia w AD**. Check the account and the lists of OUs
   and groups. A warning about a missing setting (e.g. the default OU for new accounts) means you fill it in first
   under **Ustawienia** (Settings) or in the provisioning profile.
2. Click **Pobierz skrypt** (Download script) — `CampusVdi-Delegacja-AD.ps1` — and copy it to a domain controller or
   a server with RSAT.
3. As a domain administrator (or an account allowed to change permissions on those OUs and groups), in Windows
   PowerShell 5.1:
   ```powershell
   Unblock-File .\CampusVdi-Delegacja-AD.ps1
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\CampusVdi-Delegacja-AD.ps1          # preview, no changes
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\CampusVdi-Delegacja-AD.ps1 -Apply   # write the rules
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\CampusVdi-Delegacja-AD.ps1 -Test    # [OK] for every rule
   ```
4. After about a minute the delegation check in the connector details shows everything as complete.

On a connector host with RSAT you can use the scripts from `Tools` instead: **Kopiuj polecenie** (Copy command) gives
the ready call `& "$env:ProgramFiles\CampusVDI\Connector\Tools\Grant-CampusVdiDelegation.ps1" -Account … -WhatIf`.

If you delegate before installing the connector, the card is available in the setup wizard (step *Connector AD*) and
proposes the account `gmsa-cvdi$`; if yours has another name, run the script with `-Account 'EXAMPLE\account'`.
Full description and the list of rules: [ad-delegation.md](ad-delegation.md) §3.

## 4. Upgrade

The easiest way: portal → **Agents** → *Agents to update* — the file and a complete command for every agent that runs an
older version (portal 0.11.7 or newer). The service account is filled in; the password of a
classic account is asked for. By hand:

A new MSI installs over the old one (major upgrade): the old version is removed, the new one installed. The
connector's identity (`identity.json`, certificate and DPAPI-protected key) in `%ProgramData%` **stays**, so no new
registration and no `JOINCODE` are needed.

```powershell
# gMSA
msiexec /i campusvdi-connector-<version>-win-x64.msi /qn SERVICEUSER="EXAMPLE\gmsa-cvdi$"
# classic account (the password is needed to re-create the service)
msiexec /i campusvdi-connector-<version>-win-x64.msi /qn SERVICEUSER="EXAMPLE\svc-campusvdi-conn" SERVICEPASSWORD="…"
```

The service starts by itself after the installation. After an upgrade or restart of the **portal**, the connector
(≥ 1.4.4) reconnects within 30 s — no restart is needed.

Installing an older version over a newer one is blocked. New MSI versions reach the portal with a new bundle or
`fetch-packages.sh` ([deployment-guide.md](deployment-guide.md) §6).

## 5. Changing the password of a classic service account

```powershell
sc.exe config CampusVdiConnector obj= "EXAMPLE\svc-campusvdi-conn" password= "…"
Restart-Service CampusVdiConnector
```

or reinstall the same version with the new `SERVICEPASSWORD` (as for an upgrade). The identity towards the portal does
not change.

## 6. Uninstall

```powershell
msiexec /x campusvdi-connector-<version>-win-x64.msi /qn
# or by product: Get-Package "CampusVDI Connector" | Uninstall-Package
```

Program files, the service and the Event Log source are removed. **Not removed:** `%ProgramData%\CampusVDI\Connector`
(identity and logs), the key `HKLM\SOFTWARE\CampusVDI\Connector` and the account's "Log on as a service" right. To
retire the connector completely, disable or delete it in the portal and then remove these items by hand.

## 7. Inspecting the installer without installing

You can inspect the MSI tables without installing, e.g. through the `WindowsInstaller.Installer` COM object:

- `Property.MsiHiddenProperties` = `ConfigureConnector;JOINCODE;SERVICEPASSWORD`,
- `CustomAction.ConfigureConnector` — type 11282 (exe from a file, deferred, no impersonation, `HideTarget`),
- `ServiceInstall` — `StartName=[SERVICEUSER]`, `Password=[SERVICEPASSWORD]`, automatic start,
- `LaunchCondition` — refuses a missing `SERVICEUSER`, built-in accounts and a classic account without a password.

## 8. PowerShell scripts (`script.run`)

The connector runs **only** approved scripts listed in a manifest. They run under the connector's service account in a
separate **Windows PowerShell 5.1** process with `-ExecutionPolicy AllSigned`, so they have the RSAT `ActiveDirectory`
module (`Install-WindowsFeature RSAT-AD-PowerShell` on Windows Server).

### Script folder

`%ProgramData%\CampusVDI\Connector\Scripts` — created by the installer: SYSTEM and Administrators have full control,
the service account **read only** (it cannot replace a script or the manifest). The folder holds `manifest.json` and
the `.ps1` files (no subfolders). A different folder: `Connector:ScriptsDirectory` (environment variable
`CAMPUSVDI_CONNECTOR__Connector__ScriptsDirectory`) — then you set the ACL yourself.

### Signing (AllSigned)

1. A code-signing certificate (EKU *Code Signing*) from the university CA. On the connector host: the CA certificate
   in *Trusted Root Certification Authorities* and the publisher certificate in *Trusted Publishers* (computer store —
   otherwise PowerShell asks about trust, which cannot be confirmed non-interactively).
2. Group Policy must not enforce another execution policy (`Get-ExecutionPolicy -List`: `MachinePolicy` and
   `UserPolicy` = `Undefined` or `AllSigned`). The connector checks the effective policy on every run and refuses on a
   mismatch (`script_not_allowed`).
3. Copy the templates from `Tools\Catalog` to a working folder (signing changes the files, and those in Program Files
   are replaced by an MSI upgrade), adapt the scripts and `manifest.json`, then sign, compute the hashes and write
   them to the connector's script folder (PowerShell as administrator, on the connector host):

```powershell
Copy-Item "$env:ProgramFiles\CampusVDI\Connector\Tools\Catalog" C:\CampusVDI\Scripts -Recurse
# manifest.json describes the scripts: name, file, description, roles, timeout, parameters (the helper fills in the hash)
& "$env:ProgramFiles\CampusVDI\Connector\Tools\New-CampusVdiScriptManifest.ps1" -SourceDirectory C:\CampusVDI\Scripts `
    -CertificateThumbprint <certificate thumbprint> -TimestampServer http://timestamp.digicert.com
```

The helper signs every file in the manifest (`Set-AuthenticodeSignature`, SHA-256, timestamp), verifies the signature
(`Get-AuthenticodeSignature` = `Valid`), computes SHA-256 **after** signing and writes `manifest.json` to the script
folder. Without `-CertificateThumbprint` it only verifies existing signatures. `-AllowUnsigned` is for test
environments only — the connector refuses unsigned scripts anyway.

Every change to a script means signing again and running the helper again. The connector reads the manifest on every
run (a changed file without a new hash is refused at once) and reports the script list in its heartbeat (within 60 s).

### Check

- In the portal the connector shows its list of scripts and the manifest hash; invalid manifest entries appear as its
  "last error" (`Scripts: …`) and in the connector log.
- **Skrypty** (Scripts) lists the scripts allowed for your role; every run is in the run history and in the audit log
  (`script.run`).

### Sample scripts (`Tools\Catalog`)

| Script | What it does | Extra rights for the service account |
|---|---|---|
| `Unlock-StudentAccount.ps1` | `Unlock-ADAccount` + an entry in the Application log (event 4100) | write `lockoutTime` in the student OU — the same delegation as `user.unlock` ([ad-delegation.md](ad-delegation.md)) |
| `Get-StudentLockoutSource.ps1` | events 4740 from the Security log of the PDC emulator (source computer of the lockout) | membership in `BUILTIN\Event Log Readers` on the domain controllers; firewall rule *Remote Event Log Management* |

Scripts do not accept secrets (parameters named like `Password` or `Token` are refused): arguments are stored in the
run history and the audit log.

## 9. Reports: account inventory and storage usage (read-only)

> Account cleanup (closing accounts, data retention) is in §10 and needs connector **1.2.0** or later.

From version **1.1.0** the connector runs two read-only scans. The portal checks in the heartbeat whether the
connector supports them — an older connector gets no such jobs and the report shows "connector too old — upgrade".

### 9.1 Account inventory (`directory.inventory`)

No extra rights: reading account attributes and `lastLogon` is within the default rights of *Authenticated Users*.
The connector connects to **every domain controller** (389 with signing and sealing, or 636), because `lastLogon` is
not replicated; a DC that the connector host cannot reach is shown in the report as an incomplete source. The OUs to
inventory are set in the portal (**Ustawienia → Inwentaryzacja kont**, `Inventory:SearchBases`; `prepare-ad.ps1`
fills them from `-SearchBase`).

### 9.2 Folder usage on a Windows file server (`folder.usage`)

Folder Redirection gives each user **exclusive** rights to their folder, so an ordinary account cannot read it. The
connector reads metadata only (names, sizes, dates, owner) with **backup semantics**, which needs:

1. **The connector's service account in the `Backup Operators` group on the file server** (the server's local group;
   on a domain controller the domain group). On the file server, PowerShell as administrator:
   ```powershell
   Add-LocalGroupMember -SID 'S-1-5-32-551' -Member 'EXAMPLE\gmsa-cvdi$'   # Backup Operators by SID (works on localized Windows)
   ```
   The **Uprawnienia w AD** card in the portal shows ready commands with your account and the paths from
   `StorageUsage:Roots` / `Cleanup:ArchiveRoot` (section "file server").
   Restart the connector service after the change (the process token must contain the new group). If the connector
   runs on another host than the file server, the file server checks the privilege (SMB with backup intent); the result
   is visible in the report ("SeBackupPrivilege" in the scan details) and in folder read errors.
2. **An allow-list of roots** on the connector host — the portal may only ask for these paths or folders below them:
   ```powershell
   New-ItemProperty -Path 'HKLM:\SOFTWARE\CampusVDI\Connector' -Name FolderScanRoots -PropertyType MultiString `
       -Value '\\fs01\Users$', '\\fs01\Profiles$' -Force
   Restart-Service CampusVdiConnector
   ```
   (alternatively `Connector:FolderScanRoots` in the configuration). Without the list the scan ends with
   `not_configured`.
3. In the portal: `StorageUsage:Provider = WindowsFileServer` and `StorageUsage:Roots` (**Ustawienia → Zajętość
   danych**, Storage usage) — the same UNC paths, separated by `;`. `prepare-ad.ps1 -FileServerRoot` sets both.

The scan can be interrupted, has a time limit (`StorageUsage:TimeoutMinutes`, default 240) and limited parallelism
(`StorageUsage:MaxParallelism`, default 2); folders not finished within the limit are marked as partly read.
Reparse points (junctions, OneDrive) are counted but not opened. Recommended schedule: weekly, at night.

### 9.3 Free space of the volumes (`folder.space`, connector 1.4.0+)

The same `FolderScanRoots` list and the same **Backup Operators** membership are enough to measure free space: a short
job every 15 minutes (`StorageMonitoring:IntervalMinutes`) asks for the size and free space of the volume under each
path in `StorageUsage:Roots`. It writes nothing and does not walk folders. The connector's service account **must not
have a disk quota** on the data volume — otherwise Windows reports the quota instead of the disk size (the portal then
reports `quota_limited`). Alerts and the safe order for reclaiming space: [deployment-guide.md](deployment-guide.md) §14.

Instead of the connector, the Windows file-server agent can read usage and free space locally on the file server,
without Backup Operators for the connector account: [windows-storage-agent.md](windows-storage-agent.md).

## 10. Account cleanup

From version **1.2.0** the connector runs the cleanup jobs: `user.inspect` (live account state, read only),
`user.modify`, `user.move`, `user.deleteObject`. It reports them in the heartbeat — an older connector does not get
them and the portal shows "connector too old". A protected account (built-in, `adminCount = 1`, the connector's own
account) is always refused (`protected_account`), and every object is verified by objectGUID and SID
(`sid_mismatch`).

AD permissions: the cleanup mode of the delegation scripts — [ad-delegation.md](ad-delegation.md) §3.5. Without them
the portal keeps working read-only; the heartbeat shows the missing rights (`cleanup.*`) in **Connectory**.

### 10.1 Data stage: archiving and deleting folders

The jobs `folder.archive` / `folder.delete` work **only** on subfolders of the roots in `FolderScanRoots` (§9.2) and on
folders owned by the closed account (SID from the portal).

1. The connector account in **Backup Operators** on the file server (as in §9.2) — the group grants
   `SeBackupPrivilege` **and** `SeRestorePrivilege`; the second is needed to delete and move despite the user's
   exclusive rights. This is a broad privilege — the security approval must cover this stage too.
2. Archive (only for the `Archive` action): a folder on the **same share** as the user folders (e.g.
   `\\fs01\Users$\_Archive` — moving is a rename, no data is copied), added to the connector's list:
   ```powershell
   New-ItemProperty -Path 'HKLM:\SOFTWARE\CampusVDI\Connector' -Name FolderArchiveRoots -PropertyType MultiString `
       -Value '\\fs01\Users$\_Archive' -Force
   Restart-Service CampusVdiConnector
   ```
   and in the portal `Cleanup:ArchiveRoot` (**Ustawienia → Porządkowanie kont**, Account cleanup). Note: if the
   archive lies directly under a root from `FolderScanRoots`, the usage scan lists it like a user folder.
3. Without Backup Operators the portal keeps working (reports, closing accounts); the data stage fails with
   `access_denied` for folders with exclusive rights.
