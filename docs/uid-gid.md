# Consistent UID/GID: Active Directory, TrueNAS and Linux desktops

TrueNAS preparation: [truenas-setup.md](truenas-setup.md).

> Verify this procedure on the university's own systems (§7): the acceptance criterion is "the same UID for an account
> on TrueNAS and on the VDI desktop". It also depends on whether the VDI pools run Linux or Windows and whether SMB is
> needed as well.

## 1. Why this matters

NFS with `sec=sys` does not send user names, only **numeric UIDs and GIDs**. The server checks access to the folder
`/mnt/STUDENT2/s123456` (owner `s123456`, mode `700`) by numbers only. If the account `s123456` has UID `200017` on
TrueNAS but `1873402914` on the Linux desktop, then:

- the student cannot open their own folder (to the server they are "someone else"),
- in the worst case they get access to another person's folder whose UID happens to match.

So UIDs/GIDs **must not be computed separately** on each system (mapping from the SID — idmap `rid`/`autorid` on
TrueNAS, `ldap_id_mapping = True` in SSSD). The only source is the RFC 2307 attributes in AD that the portal sets.

## 2. Source of truth: RFC 2307 attributes in AD set by the portal

| Attribute | Where | Who sets it | Portal setting |
|---|---|---|---|
| `uidNumber` | student account | the portal when creating the account (unique, from a pool) | `Accounts:UidNumberFrom` / `Accounts:UidNumberTo` (default 200000–299999) |
| `gidNumber` | student account (primary group) | the portal | `Accounts:GidNumber` |
| `unixHomeDirectory` | student account | the portal | `Accounts:UnixHomeDirectoryPattern` (default `/home/{username}`) |
| `gidNumber` | the student **group** (example `grpHorizonUsers` = 20000) | **AD administrator, once** | the same value as `Accounts:GidNumber` |
| `loginShell` | student account | optional (e.g. `/bin/bash`) | — |

- The portal's UID pool **must not overlap** with UIDs already given to other accounts (staff, other systems). Check
  the values in use before deployment:

  ```powershell
  Get-ADUser -LDAPFilter "(uidNumber=*)" -Properties uidNumber |
      Sort-Object uidNumber | Select-Object SamAccountName, uidNumber -Last 20
  ```

- The primary group must have a `gidNumber`, otherwise TrueNAS and SSSD cannot resolve the owner group
  (`chown s123456:grpHorizonUsers` fails with `group not found`). The examples in this documentation use
  **`grpHorizonUsers` = 20000** (owner group of the folders, `Accounts:GidNumber`) and **`grpHorizonAdmin` = 20001**
  (storage administrators):

  ```powershell
  Get-ADGroup grpHorizonUsers -Properties gidNumber
  Set-ADGroup grpHorizonUsers -Replace @{ gidNumber = 20000 }  # value = Accounts:GidNumber
  Set-ADGroup grpHorizonAdmin -Replace @{ gidNumber = 20001 }
  Get-ADUser s123456 -Properties uidNumber, gidNumber, unixHomeDirectory
  ```

- The connector account's right to write these attributes: [ad-delegation.md](ad-delegation.md).

## 3. TrueNAS SCALE: idmap backend `ad`

After joining AD, TrueNAS uses the **`rid`** backend by default (UID computed from the account's RID) — that does
**not** work with UIDs set by the portal. Set the **`ad`** backend (reads `uidNumber`/`gidNumber` from AD):

*Credentials → Directory Services → Active Directory → Advanced / Idmap* (names depend on the version):

| Setting | Value |
|---|---|
| Domain | the university's NetBIOS domain, e.g. `EXAMPLE` |
| Idmap backend | **`AD`** |
| Schema mode | **`RFC2307`** |
| Range low / high | a range covering **both** the portal's UID pool **and** the groups' `gidNumber`, e.g. `10000` – `2999999` |
| Unix primary group | **enabled** — the primary group from the account's `gidNumber`, not from the Windows `primaryGroupID` |
| Unix NSS info | enabled — `unixHomeDirectory` and `loginShell` from AD |
| Use Default Domain | see [truenas-setup.md](truenas-setup.md) §6 (affects the group name in `getent`) |

Notes:

- An account or group with a UID/GID **outside** the idmap range cannot be resolved by TrueNAS — the wrapper answers
  `ERR user not found` / `group not found`.
- The domain range must not overlap the `BUILTIN`/default (`*`) range configured in TrueNAS.
- **Changing the backend on an existing system changes the owner mapping of existing files** (files store the numbers
  from the previous backend). When migrating from `rid`, plan a `chown -R` of the existing folders, or switch to `ad`
  before the portal creates the first folders.
- After changes clear the cache: `net cache flush` (or restart the directory service in the UI).

Verification on TrueNAS (*System → Shell*):

```bash
wbinfo -t                                   # trust with the domain
getent passwd s123456                       # s123456:*:200017:20000::/home/s123456:/bin/bash
getent group grpHorizonUsers                # grphorizonusers:x:20000:
id s123456                                  # uid=200017(s123456) gid=20000(grphorizonusers)
ls -ln /mnt/STUDENT2 | head                 # owners as numbers — must match uidNumber
```

## 4. Linux desktops in Horizon: SSSD without ID mapping

Linux pools (Horizon Agent for Linux) join AD with `realm join` (SSSD) or winbind. There too the UID must come from the
AD attributes, not from SID mapping.

### 4.1 SSSD (recommended)

```ini
# /etc/sssd/sssd.conf (domain section, file 600 root:root)
[domain/example.edu]
id_provider = ad
access_provider = ad
ldap_id_mapping = False              # UID/GID from uidNumber/gidNumber, NOT from the SID
use_fully_qualified_names = False    # sign-in as "s123456", not "s123456@example.edu"
fallback_homedir = /home/%u          # when the account has no unixHomeDirectory
default_shell = /bin/bash
cache_credentials = True
```

After a change: `systemctl restart sssd && sss_cache -E`.

Pitfall: `realm join` sets `ldap_id_mapping = True` by default — UIDs then look like `1873402914` and do **not** match
TrueNAS. This is the most common cause of "Permission denied" on NFS with a correct folder owner.

### 4.2 Winbind (alternative)

If the desktop image uses winbind, `smb.conf` must use the same backend as TrueNAS:

```ini
idmap config EXAMPLE : backend = ad
idmap config EXAMPLE : schema_mode = rfc2307
idmap config EXAMPLE : range = 10000-2999999
idmap config EXAMPLE : unix_primary_group = yes
idmap config EXAMPLE : unix_nss_info = yes
```

### 4.3 Mounting the home folder (autofs)

```text
# /etc/auto.master.d/home.autofs
/home  /etc/auto.home  --timeout=600

# /etc/auto.home  (Storage:NfsExportPath + user name)
*  -fstype=nfs4,rw,hard,sec=sys  truenas.example.edu:/mnt/STUDENT2/&
```

`unixHomeDirectory` from the portal (`Accounts:UnixHomeDirectoryPattern`, default `/home/{username}`) must point to the
path mounted by autofs.

## 5. Windows desktops

With Windows pools access goes over **SMB**, where permissions are based on SIDs, not UIDs — UID/GID consistency then
only matters for parallel NFS access.

## 6. Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `ERR user not found` from the wrapper when creating a folder | account without `uidNumber`, UID outside the TrueNAS idmap range, or AD replication not complete yet | check `getent passwd` and the idmap range; the provisioning step can be retried after a few minutes |
| `ERR group not found` | group without `gidNumber` or a different name (`EXAMPLE\domain users`) | §2, [truenas-setup.md](truenas-setup.md) §6 |
| `id s123456` on the desktop shows another UID than on TrueNAS | `ldap_id_mapping = True` in SSSD or idmap `rid` | §4 |
| Files on the NAS owned by `nobody`/`4294967294` | NFSv4 idmapd with different domains, or the user unknown on the client | the same `Domain` in `/etc/idmapd.conf` on client and server, or `sec=sys` with numeric UIDs (`nfs4_disable_idmapping`) |
| The student sees the folder but gets `Permission denied` | UID mismatch (above) or the folder is locked (`chmod 000`) in the portal | compare `ls -ln` on the NAS with `id` on the desktop; check the folder state in the portal |

## 7. Acceptance test (at the site)

1. Create a test account in the portal (e.g. `s999001`) — the portal assigns a `uidNumber` from the pool and creates
   the folder.
2. AD: `Get-ADUser s999001 -Properties uidNumber, gidNumber` → note the values.
3. TrueNAS: `getent passwd s999001`, `stat -c '%u:%g %a' /mnt/STUDENT2/s999001` → the same numbers, mode `700`.
4. Linux desktop from the pool: sign in as `s999001`, `id` → the same numbers; `touch ~/test && ls -ln ~/test`.
5. TrueNAS: `ls -ln /mnt/STUDENT2/s999001/test` → owner = `uidNumber` from AD.
6. Another student cannot open the folder of `s999001` (`Permission denied`).
7. Lock the folder in the portal → `s999001` loses access; unlock → access returns.

- [ ] The portal's UID pool does not collide with existing `uidNumber` values in AD.
- [ ] The students' primary group has `gidNumber` = `Accounts:GidNumber`.
- [ ] TrueNAS: idmap `ad`, `RFC2307`, the range covers UIDs and GIDs, `unix_primary_group` enabled.
- [ ] Desktops: SSSD `ldap_id_mapping = False` (or winbind with idmap `ad`), autofs mounts `/home/%u` from the NAS.
- [ ] Steps 1–7 done — the same UID in AD, on TrueNAS and on the desktop.
