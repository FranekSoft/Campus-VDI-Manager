# CampusVDI Storage Agent for Windows — installing on the file server

The file-server agent (kind `storage-windows`) runs **on** the Windows file server that holds the user folders (Folder
Redirection, home folders). Instead of the connector scanning the server over SMB, it scans locally:

- the server's volumes: capacity, free space, SMB shares (`volume.list`),
- user folders: size, number of files, owner, last write (`folder.usage`), including folders that only the user has
  rights to.

By default the agent **only reads**. It can archive and delete user folders only after the administrator of this server
allowed it (`ENABLECLEANUP=1`, §4.1). It does not set NTFS or FSRM quotas.

Use it as the source for the storage-usage report and free-space monitoring
([deployment-guide.md](deployment-guide.md) §10.2 and §14) when you do not want to put the connector account into
Backup Operators on the file server.

## 1. Requirements

| Item | Requirement |
|---|---|
| System | Windows Server 2016 or later, x64 (tested on Windows Server 2022); no .NET installation needed — the MSI includes the runtime |
| Network | **outbound** HTTPS 443 to the portal only (through the WAF, paths `/api/agent/*`); the agent opens no port |
| Installing user | local administrator of the file server |
| Portal | the portal version shipped with the same release, a registration code of the kind **storage-windows** |
| Portal certificate | trusted by Windows, or a PEM file with the CA (`PORTALCA`) |

The installer creates the service account itself: the virtual account **`NT SERVICE\CampusVdiStorageAgent`**. No AD
account, gMSA or password is needed. The installer grants this account only two local rights:

- `SeServiceLogonRight` (log on as a service),
- `SeBackupPrivilege` (*Back up files and directories*) — lets it read folder sizes and owners regardless of their ACLs,
- only with `ENABLECLEANUP=1`: `SeRestorePrivilege` (*Restore files and directories*) — lets it move and delete folders
  regardless of their ACLs.

At start the agent enables `SeBackupPrivilege` and **removes every other privilege from its token** (only
`SeChangeNotifyPrivilege` remains). The account is not a member of Administrators or Backup Operators. The agent
refuses to start as LocalSystem, LocalService or NetworkService.

> **Group Policy.** If the right *Back up files and directories* is set by a domain GPO, the policy **overwrites** the
> installer's entry at the next refresh (`gpupdate`) and the agent loses access to the folders (in **Agenci**: check
> `fileserver.backupPrivilege` = error). Then add `NT SERVICE\CampusVdiStorageAgent` to that right in the GPO for the
> file servers (with the approval of the university's security team).

> **Scope of the privilege.** `SeBackupPrivilege` technically allows reading file **content** too. The agent does not
> read it (only folder and file metadata), but for your risk assessment treat the service account like a backup
> account.

## 2. Registration code

Portal → **Agenci → Nowy agent** (Agents → New agent), kind **Agent serwera plików Windows** (Windows file-server
agent), name e.g. `fs01`. The portal shows the code `CVDC1.…` (valid 24 hours, single use) and the ready `msiexec`
command. One agent per file server.

From the command line on the portal server:

```bash
cd /opt/campusvdi && sudo docker compose exec api dotnet CampusVdi.Api.dll connector-create "fs01" --kind storage-windows
```

## 3. Installation

Download `campusvdi-storage-agent-windows-<version>-win-x64.msi` from the portal (**Agenci**) or from the release
(checksum in `SHA256SUMS.txt`). On the file server, in PowerShell as administrator:

```powershell
msiexec /i campusvdi-storage-agent-windows-<version>-win-x64.msi /qn /l*v C:\Temp\cvdi-agent-install.log `
  JOINCODE="CVDC1.…" SCANROOTS="D:\Data\RedirectedFolders;E:\Home"
```

| MSI property | Meaning |
|---|---|
| `JOINCODE` | the code from the portal (required at the first installation; not written to the MSI log) |
| `SCANROOTS` | allow-list of **local** folders that contain the user folders, separated by `;`. The agent scans only the direct subfolders of these folders and refuses any other path. An entry `D:\Data\RF|\\fs01-alias\RF$` states explicitly the UNC path under which the folder appears in the portal |
| `SERVERNAME` | server name used in UNC paths (default: the computer name), e.g. the DNS alias users connect to |
| `ENABLECLEANUP` | `1` = the portal may archive and delete the folders below `SCANROOTS` (§4.1); `0` = takes the consent back. Omitted = unchanged; at the first installation: no consent |
| `ARCHIVEROOTS` | existing archive folders separated by `;`, one per volume with user folders, outside the `SCANROOTS` folders, e.g. `D:\_Archive`. Without them only deleting works |
| `PORTALCA` | full path of a PEM file with the CA of the portal certificate, when Windows does not trust it. The service account must be able to read it (e.g. `C:\ProgramData\CampusVDI\StorageAgent\portal-ca.pem`) |

The UNC path of a folder is built from the deepest SMB share that contains it (`D:\Data\RedirectedFolders` in the share
`RedirectedFolders$` = `\\fs01\RedirectedFolders$`); without a share, from the administrative share (`\\fs01\D$\Data\…`).
**DFS** shares and **clustered** shares (file server roles in a cluster) are not in the local share registry — give their
path explicitly after `|`.

The installer:

1. copies the program to `C:\Program Files\CampusVDI\StorageAgent`,
2. stores the settings in `HKLM\SOFTWARE\CampusVDI\StorageAgent` (`ScanRoots`, `ServerName`, `PortalCaCertificateFile`;
   the service account can only read the key),
3. creates the data folder `%ProgramData%\CampusVDI\StorageAgent` (access: SYSTEM, Administrators, the service account),
4. grants the rights from §1 and installs the service **CampusVdiStorageAgent** (automatic delayed start, restart after
   failure),
5. writes the code to a `join-code` file; the agent registers at its first start and deletes the file.

After about a minute the agent is *online* in **Agenci**, with checks: account without administrator rights,
`SeBackupPrivilege` enabled, every folder on the list accessible (with the number of folders).

The agent's private key is protected with **DPAPI** (machine scope) in the identity file in the data folder. A copy of
the file on another computer is useless.

## 4. Portal

**Ustawienia → Zajętość danych** (Settings → Storage usage):

- `StorageUsage:Provider` = **WindowsAgent** (save and **Uruchom ponownie usługi**, Restart services),
- `StorageUsage:Roots` = the UNC paths of the folders (as the agent reports them in its telemetry `fileserver.root.N`),
  separated by `;`. An empty list = the folder report covers all folders of all agents, but **free space is not
  measured** (the setup wizard points this out). Server names are compared by their first label:
  `\\fs01.example.edu\RF$` = `\\FS01\RF$`.

The portal scans all enabled `storage-windows` agents and merges the results. When an agent is offline its folders show
an error in that run, and their folders are **not** marked as gone. Free-space monitoring then uses the agents'
`volume.list`; a volume keeps the same identity as with the connector, so history and alerts continue after you switch
the provider.

A TrueNAS server can be read in the same report: connect a TrueNAS storage agent and turn on
`StorageUsage:IncludeTrueNas` (no restart needed). The report shows the resource of every folder and totals per resource.

### 4.1 Archiving and deleting folders (agent ≥ 0.3.0)

Off by default. The consent is given on the file server, in PowerShell as administrator:

```powershell
New-Item -ItemType Directory -Force D:\_Archive
```

```powershell
msiexec /i campusvdi-storage-agent-windows-<version>-win-x64.msi /qn /l*v C:\Temp\cvdi-agent-install.log ENABLECLEANUP=1 ARCHIVEROOTS="D:\_Archive"
```

If the version of this MSI is **already installed**, add `REINSTALL=ALL` — otherwise the service is not restarted and the
consent does not take effect. The same command with `ENABLECLEANUP=0` takes it back. The archive folder must be on the **same volume** as the user
folders; let only administrators access it. Archiving frees no space, only deleting does.

In the portal:

- turn on **Ustawienia → Porządkowanie kont** (Settings → Account clean-up, `Cleanup:Enabled`),
- a single folder: **Katalogi → Wszystkie zasoby** (Folders → All resources) → archive or delete icon → type the folder name.
  The account must be disabled in AD or no longer exist. The portal works in the background and checks the account once
  more right before the change,
- many accounts: a campaign in **Porządkowanie** (Clean-up) with a data stage. Folders may lie on different servers; the dry
  run shows the accounts that will be skipped because one of their resources does not allow clean-up.

The portal cannot restore deleted data. Check the backup of the file server before the first use.

## 5. Diagnostics

```powershell
& 'C:\Program Files\CampusVDI\StorageAgent\CampusVdi.StorageAgent.Windows.exe' probe          # volumes, shares, listed folders (JSON)
& 'C:\Program Files\CampusVDI\StorageAgent\CampusVdi.StorageAgent.Windows.exe' probe --scan   # + folder sizes
Get-Content "$env:ProgramData\CampusVDI\StorageAgent\Logs\agent-*.log" -Tail 50
Get-Service CampusVdiStorageAgent
```

`probe` started from an administrator console runs under the **administrator's** account, not the service account — it
shows what the agent sees but does not check the service account's rights. The first line of the service log shows the
version, the account and the list of privileges (`SeBackupPrivilege, SeChangeNotifyPrivilege`). Start-up events and
errors also go to the Application log (source *CampusVDI Storage Agent*). The installer writes `Logs\setup.log`.

| Symptom | Cause |
|---|---|
| the agent does not appear in the portal | no HTTPS 443 to the portal, certificate not trusted (`PORTALCA`), code expired or of another kind (`kind_mismatch` in the audit log) |
| `fileserver.backupPrivilege` = error | a GPO overwrote the right (§1), or the service was not restarted |
| folder on the list: access denied | folder outside `SCANROOTS`, a typo, volume unavailable |
| `cleanup_not_allowed` in the portal | no consent: `ENABLECLEANUP=1` (§4.1), or an agent older than 0.3.0 |
| `fileserver.restorePrivilege` = error | a GPO overwrote the right *Restore files and directories* — as with `SeBackupPrivilege` (§1) |
| folder "failed" in the portal while the agent works | `StorageUsage:Roots` does not match the agent's `fileserver.root.N` (different share or server name) |

## 6. Upgrade and uninstall

- **Upgrade:** the portal has the complete command (Agents → *Agents to update*); run the newer MSI (without `JOINCODE`). Identity, settings and rights stay; the installer refuses a lower
  version. Properties (`SCANROOTS` etc.) given during an upgrade replace the previous ones.
- **After a portal upgrade** the agent (≥ 0.2.2) reconnects by itself within 30 s; no service restart is needed.
- **Changing the folder list** without an upgrade: edit `ScanRoots` in the registry (REG_MULTI_SZ) and run
  `Restart-Service CampusVdiStorageAgent`.
- **Uninstall** (*Programs and Features* or `msiexec /x`): removes the service and the program and **revokes** the
  rights of the service account. The data folder (identity, logs) and the registry key stay — a reinstall comes back as
  the same agent. To remove the agent completely, also delete `%ProgramData%\CampusVDI\StorageAgent`,
  `HKLM\SOFTWARE\CampusVDI\StorageAgent` and the entry in **Agenci**.

## 7. Not yet verified on a production server

Installation, registration, rights, reading a folder with exclusive user rights, upgrade and uninstall are tested on a
clean Windows Server 2022. Not yet verified:

- a domain-joined server with a GPO that sets `SeBackupPrivilege` (§1),
- DFS and clustered shares, ReFS volumes, mount points without a drive letter,
- a large server (millions of files) — scan time and disk load,
- operation with a real portal through the WAF,
- the MSI is **not code-signed** yet; Windows SmartScreen or AppLocker may warn about or block it.
