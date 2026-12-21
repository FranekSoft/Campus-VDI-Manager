# Preparing TrueNAS SCALE for CampusVDI Manager

The portal can create students' home folders on TrueNAS SCALE in two ways:

| | **SSH + wrapper** (provider `Ssh`, §1–§11) | **Storage agent** (provider `Agent`, §12) |
|---|---|---|
| Connection | portal → TrueNAS, SSH 22, key, `sudo` for one script | agent → portal, HTTPS 443, certificate from the portal's CA |
| On TrueNAS | local user `svc-campusvdi` + wrapper script | Custom App (container), no SSH account, no sudo, no open port |
| Extras | — | inventory of all folders (orphaned folders), archiving/deleting in the cleanup data stage |

Sections 3 (data set, POSIX ACL), 6 (group) and 8 (NFS) apply to both. UID/GID consistency between TrueNAS and the
desktops: [uid-gid.md](uid-gid.md).

> Field names in the TrueNAS interface follow TrueNAS SCALE 24.10/25.04 and may differ in other versions. Check every
> value from the table in §9 on the university's instance.

## 1. How the SSH variant works

The portal does **not** mount the NFS share (the container cannot resolve AD names to UIDs, and `root_squash` blocks
`chown`). Instead it connects over SSH to TrueNAS as `svc-campusvdi` and runs **one** script through `sudo` — the
wrapper `campusvdi-folder.sh`. The wrapper validates every argument and does what an administrator would do by hand:

```bash
mkdir /mnt/STUDENT2/{username}
chown {username}:"domain users" /mnt/STUDENT2/{username}
chmod 700 /mnt/STUDENT2/{username}
```

```
portal (api/worker) ──SSH 22, ed25519 key, pinned host key──► TrueNAS
                       sudo -n /mnt/STUDENT2/.admin/campusvdi-folder.sh <action> <arguments…>
```

Wrapper actions: `ping`, `create`, `lock` (`chmod 000`), `unlock` (`chmod` to the configured mode), `quota`
(`zfs set userquota@`), `usage` (`zfs get userused@`/`userquota@`), `exists`. The first output line is `OK …` or
`ERR <reason>`, with a non-zero exit code on error.

## 2. Prerequisites

| Requirement | How to check |
|---|---|
| TrueNAS SCALE joined to the AD domain (winbind), idmap backend **`ad`** for the domain | *Credentials → Directory Services*; `wbinfo -t` returns `succeeded`; details in [uid-gid.md](uid-gid.md) |
| Student accounts have `uidNumber` in AD, the owner group has `gidNumber` (RFC 2307 — set by the portal) | `getent passwd <user>` returns a UID from the portal's pool |
| A data set for home folders, e.g. `STUDENT2` (mounted at `/mnt/STUDENT2`), **ACL type = POSIX** | §3 |
| SSH service on, password sign-in off | *System → Services → SSH* |
| TCP 22 from the portal host (containers `api` and `worker`) to TrueNAS | `nc -zv truenas.example.edu 22` from the Docker host |

## 3. Data set and ACL type

The data set must have **ACL type = POSIX**. With NFSv4 ACLs (preset *SMB* or *Multiprotocol*) `chmod` can wipe or
overwrite the ACL, and folder permissions start to drift.

1. *Datasets* → select the data set (e.g. `STUDENT2`) → *Edit* → *Advanced Options*:
   - **ACL Type:** `POSIX`,
   - **ACL Mode:** `Discard` (the only option with POSIX),
   - preset when creating a new data set: **Generic**.
2. Permissions of the data set itself (the base folder): owner `root`, group `root`, mode `755` — students may only
   enter their own subfolder and cannot create anything in the base folder (including symbolic links).
3. Check in *System → Shell* (as administrator):

   ```bash
   zfs list -o name,mountpoint          # exact data set name, e.g. STUDENT2 or tank/STUDENT2
   zfs get acltype,aclmode STUDENT2     # acltype = posix (posixacl), aclmode = discard
   stat -c '%U:%G %a' /mnt/STUDENT2     # root:root 755
   ```

Put the data set name from `zfs list` (the `NAME` column, not the mount path) into `DATASET` of the wrapper
configuration (§5) — it is needed for quotas (`userquota@`) and usage (`userused@`).

## 4. The `svc-campusvdi` user

A local TrueNAS account (not an AD account), authenticated **by key only**.

### 4.1 The portal's key

Generate the key in the portal: **Ustawienia → Katalogi domowe (TrueNAS)** (Settings → Home folders) or the wizard's
*Katalogi domowe* step offers to generate a key pair (ECDSA P-256) and shows the public key line
`ecdsa-sha2-nistp256 …` to paste into TrueNAS. Alternatively paste your own private key (OpenSSH or PEM, without a
passphrase). The private key is a write-only secret: stored encrypted in the database and never returned by the API
(§9).

### 4.2 Creating the account

*Credentials → Users → Add*:

| Field | Value |
|---|---|
| Username / Full Name | `svc-campusvdi` / `CampusVDI Manager (portal)` |
| Password | **Disable Password** (account without a password) |
| Primary group | a new group `svc-campusvdi` (no membership in `builtin_administrators` or any other group) |
| Home directory | a folder on an application data set or a separate one, e.g. `/mnt/tank/home/svc-campusvdi` — **not** in the exported `STUDENT2` |
| Shell | `bash` (a shell is needed to run `sudo …`; `nologin` stops the portal from working) |
| SSH: Authorized Keys / SSH Public Key | the portal's public key, preferably with restrictions (below) |
| SSH password login | **off** |
| Allowed sudo commands with no password | **only** `/mnt/STUDENT2/.admin/campusvdi-folder.sh` |
| Allowed sudo commands (with password) | empty |
| SMB User | off |

Recommended form of the key entry (restricts the source address and disables port forwarding, agent forwarding, X11
and PTY):

```
from="192.0.2.15",restrict ecdsa-sha2-nistp256 AAAA… campusvdi-portal
```

`192.0.2.15` is the address from which TrueNAS sees the portal's containers (the Docker host's address after NAT).

> A sudo rule with just the path allows any arguments — on purpose: the wrapper checks the arguments (user name
> `^[a-z0-9._-]{1,20}$` + `getent passwd`, paths only below the base folder, modes and groups from an allow-list).

### 4.3 SSH service

*System → Services → SSH → Configure*: **Allow Password Authentication** off, port 22 (or another — then
`Storage:Ssh:Port`), service on and started automatically. If TrueNAS has firewall rules or allowed-address lists,
allow the portal host's address.

## 5. Installing the wrapper

The wrapper lives on a **data** data set, not on the boot pool — a TrueNAS update overwrites the system file system,
the data set survives. The template is `deploy/truenas/campusvdi-folder.sh` (in `/opt/campusvdi` on the portal
server).

```bash
# as administrator in System → Shell (sudo -i)
mkdir -p /mnt/STUDENT2/.admin
chown root:root /mnt/STUDENT2/.admin && chmod 700 /mnt/STUDENT2/.admin
# copy the file from the portal server (e.g. scp as administrator), then:
install -o root -g root -m 700 campusvdi-folder.sh /mnt/STUDENT2/.admin/campusvdi-folder.sh
```

The wrapper configuration is a file **next to the script**: `/mnt/STUDENT2/.admin/campusvdi-folder.conf`
(`root:root`, `600`). The file is **parsed** (only known `KEY=value` keys), never run with `source`. Without the file the
defaults written in the script apply.

```ini
# /mnt/STUDENT2/.admin/campusvdi-folder.conf
BASE=/mnt/STUDENT2
DATASET=STUDENT2
GROUP=domain users
MODE=700
# Modes and groups the portal may ask for (Storage:Permissions:Mode / Storage:Permissions:Group),
# comma-separated (group names may contain spaces). Empty ALLOWED_GROUPS = GROUP only.
ALLOWED_MODES=700,750,770
ALLOWED_GROUPS=domain users
```

The values must match the portal settings (`Storage:BasePath`, `Storage:Permissions:Group`,
`Storage:Permissions:Mode`). The portal checks the base folder in its health check (`ping` returns `base=`), so a
`BasePath` mismatch shows in `/api/health/ready`.

The `.admin` folder is inside the exported data set but has mode `700 root` — over NFS with `root_squash` nobody can
enter it, and the wrapper refuses user names starting with a dot, so it cannot be named as a "student folder". If the
university's policy requires it, put the wrapper and the `.conf` on a separate, non-exported data set — then change
the path in the sudo rule and in `Storage:Ssh:WrapperPath`.

### 5.1 Path allow-list

A student folder can **only** be `{BasePath}/{user name}` — checked twice:

| Rule | Portal | Wrapper |
|---|---|---|
| Absolute, canonical base path (no `.`, `..`, `//`, trailing `/`, hidden segments), ASCII `[A-Za-z0-9._-]` only | at start (`Storage:BasePath`) | on every call (`BASE` from `.conf`) |
| `Storage:FolderPathPattern` = exactly `{BasePath}/{username}` | at start | — (the wrapper always builds `$BASE/<user>`) |
| User name `^[a-z0-9][a-z0-9._-]{0,19}$` (no `.admin`, `..`, `-option`, `/`) | before every SSH call | before every action + `getent passwd` |
| Path already canonical, directly below the base, no non-ASCII look-alikes (e.g. `／`, `․․`) | when computing the path | — (the path never comes from outside) |
| No symbolic links: base = `readlink -f` of the base, the folder is not a symlink and does not resolve elsewhere | — (the portal does not see the file system) | before every action (exit code 5 / 6) |

The portal **never sends paths** to TrueNAS — only the user name; the wrapper computes the path from its own
configuration.

## 6. Group and data set names at the site

The folder's owner group depends on **Use Default Domain** (winbind `use default domain`) in the AD configuration of
TrueNAS:

```bash
getent group "domain users"          # Use Default Domain on → name without prefix
getent group 'EXAMPLE\domain users'  # off → name with the NetBIOS domain prefix
getent passwd s123456                # student account: UID from the portal's pool, not from the RID range
id s123456
```

Enter the name that works (exactly as `getent` returns it, including the space and case) in `GROUP` and
`ALLOWED_GROUPS` of the `.conf` and in `Storage:Permissions:Group`. A localized AD may have a translated name for
"Domain Users" (e.g. "Użytkownicy domeny" in Polish) — then use that name. Data set name: §3 (`zfs list`).

## 7. Host key fingerprint (pinning)

The portal **refuses to connect** if the TrueNAS host key does not match `Storage:Ssh:HostKeyFingerprint`. By default
only the `ssh-ed25519` algorithm is negotiated (`Storage:Ssh:HostKeyAlgorithm`), so you pin the ed25519 key:

```bash
# on TrueNAS (System → Shell) — a trusted source
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
# 256 SHA256:Xb3m…q0 root@truenas (ED25519)
```

Enter `SHA256:Xb3m…q0` (exactly as `ssh-keygen` prints it, with the `SHA256:` prefix). **Sprawdź połączenie** (Test
connection) in the portal also reads the host key (without signing in) and shows its fingerprint — **compare it with
the value from the console**, otherwise you pin a key you have not verified. After reinstalling TrueNAS without
restoring its configuration the host key changes and the portal stops connecting (on purpose) — update the
fingerprint.

## 8. NFS export

*Shares → NFS → Add*:

| Field | Value |
|---|---|
| Path | `/mnt/STUDENT2` |
| Networks / Hosts | **only** the VDI desktop subnets (e.g. `10.20.0.0/16`), not the whole campus network |
| Maproot User / Group | empty (`root_squash` stays — the client's root has no root rights on the share) |
| Mapall User / Group | empty (client UID = account UID) |
| Security | `sys`; `krb5p` is the direction of the CampusVDI storage server |

With `sec=sys` the server trusts the UID sent by the client — so the export must be limited to trusted desktop subnets,
and UID/GID consistency is mandatory ([uid-gid.md](uid-gid.md)). Mounting on a Linux desktop (autofs):
`truenas.example.edu:/mnt/STUDENT2/&` for the key `*` — the value of `Storage:NfsExportPath` in the portal.

## 9. Values to collect at the site

| Parameter | Portal setting | Wrapper `.conf` | Value at the site |
|---|---|---|---|
| TrueNAS SCALE version | — | — | |
| SSH host and port | `Storage:Ssh:Host`, `Storage:Ssh:Port` | — | |
| ed25519 host key fingerprint | `Storage:Ssh:HostKeyFingerprint` | — | |
| Wrapper path | `Storage:Ssh:WrapperPath` | — | `/mnt/STUDENT2/.admin/campusvdi-folder.sh` |
| Base folder | `Storage:BasePath`, `Storage:FolderPathPattern` | `BASE` | `/mnt/STUDENT2` |
| ZFS data set name | `Storage:Dataset` | `DATASET` | |
| Owner group | `Storage:Permissions:Group` | `GROUP`, `ALLOWED_GROUPS` | |
| Folder mode | `Storage:Permissions:Mode` | `MODE`, `ALLOWED_MODES` | `700` |
| NFS export | `Storage:NfsExportPath` | — | |

Set these values in the portal: **Ustawienia → Katalogi domowe (TrueNAS)** or the wizard's *Katalogi domowe* step. They
are stored in the database and take effect after **Uruchom ponownie usługi** (Restart services). **Sprawdź
połączenie** reads the TrueNAS host key (without signing in) and shows its fingerprint for comparison with
`ssh-keygen -lf` on TrueNAS; when the fingerprint matches and a private key is set, it signs in and runs the wrapper's
`ping`. The private key is a write-only secret — pasted or generated in the portal (§4.1), encrypted in the database
and never returned by the API.

Outside demo mode an empty provider means `Ssh`. An invalid configuration (no host, fingerprint or key, a path pattern
other than `{BasePath}/{username}`) is reported as "not configured" in the wizard and in `/api/health/ready`. To undo a
value that stops the services from starting:
`cd /opt/campusvdi && sudo docker compose run --rm --no-deps api setting-reset Storage:Provider`.

## 10. Verification (acceptance checklist)

From a host with the portal's private key (e.g. a copy kept by the administrator), with `K` pointing to it:

```bash
K=./portal-key; H=svc-campusvdi@truenas.example.edu; W=/mnt/STUDENT2/.admin/campusvdi-folder.sh
ssh -i $K $H sudo -n $W ping                 # OK version=… base=/mnt/STUDENT2
ssh -i $K $H sudo -n $W exists s123456        # OK no  (or OK yes mode=… owner=…)
ssh -i $K $H sudo -n $W create s123456 700 'domain users'
ssh -i $K $H sudo -n $W usage s123456         # OK used=… quota=…
ssh -i $K $H sudo -n $W lock s123456 && ssh -i $K $H sudo -n $W unlock s123456 700
ssh -i $K $H sudo -n /usr/bin/id              # MUST fail (no sudo rule)
ssh -i $K $H sudo -n $W create ../etc 700 'domain users'   # ERR invalid username
ssh -o PasswordAuthentication=yes -o PubkeyAuthentication=no $H   # MUST fail
```

If the key was generated in the portal and you have no copy, run the same actions through the portal instead (create
a test account, lock and unlock its folder) and run the negative tests with another key added temporarily.

- [ ] `svc-campusvdi` signs in by key only; password sign-in is refused.
- [ ] `sudo -l` for `svc-campusvdi` shows only the wrapper; every other command through sudo is refused.
- [ ] Wrapper and `.conf`: `root:root`, `700` / `600`, on the data data set.
- [ ] `acltype=posix` on the data set; base folder `root:root 755`.
- [ ] `getent passwd <student>` returns a UID from the portal's pool; `getent group "<group>"` works.
- [ ] A created folder has owner `<student>:<group>` and mode `700`; the student mounts it over NFS from a VDI desktop
      and writes a file; another student has no access.
- [ ] After `lock` the student has no access over NFS; after `unlock` access returns.
- [ ] `/api/health/ready` reports `storage: Healthy`.
- [ ] A changed `Storage:Ssh:HostKeyFingerprint` makes the connection fail (`storage: Unhealthy`).

## 11. Rollback

1. In the portal set `Storage:Provider` to `Fake`, or stop `api`/`worker`.
2. On TrueNAS: remove the key from the `svc-campusvdi` account, clear the sudo rule, delete the account.
3. Delete `/mnt/STUDENT2/.admin` (student folders stay untouched).

Moving to the storage agent: install the agent first and switch `Storage:Provider` to `Agent` (§12), check creating
and locking a folder, then do steps 2–3 above.

## 12. Storage agent as a TrueNAS Custom App

The agent connects **only outbound** to the portal (`/api/agent/*` on 443). No port is opened on TrueNAS and there is
no SSH account or sudo. It registers with a one-time code (`CVDC1.…`, 24 hours) issued in the portal **for the kind
"Agent katalogów TrueNAS"** (TrueNAS folder agent); a connector code does not work for an agent and vice versa
(`kind_mismatch`). It applies the same rules as the wrapper (user name pattern, only `{BasePath}/{username}`, no
symbolic links) and sets the owner by **numbers**: the account's `uidNumber` and `Accounts:GidNumber` (required with
this provider; [uid-gid.md](uid-gid.md)). It refuses to take over an existing folder owned by someone else
(`owner_mismatch`).

Requirements: TrueNAS SCALE 24.10 or later (apps on Docker, "Install via YAML"); outbound 443 from TrueNAS to the
portal; the data set with **ACL type = POSIX** (§3); a small data set for the agent's identity readable by root only,
e.g. `tank/apps/campusvdi-agent` (`chmod 700`) — it holds the agent's private key.

### 12.1 Load the image (offline)

TrueNAS with internet access needs no preparation: the image is public and the app pulls it on its own. Go to §12.2.

Without internet access, the image comes with the bundle and the release as `campusvdi-storage-agent-<version>-container.tar.gz`; the portal also
offers it under **Agenci** (Agents) with its SHA-256. Copy it to TrueNAS and load it in *System → Shell*:

```bash
sha256sum campusvdi-storage-agent-<version>-container.tar.gz   # compare with SHA256SUMS.txt or the portal
sudo docker load -i campusvdi-storage-agent-<version>-container.tar.gz
sudo docker image ls ghcr.io/franeksoft/campus-vdi-manager/campusvdi-storage-agent   # tag <version>
```

The loaded image is `ghcr.io/franeksoft/campus-vdi-manager/campusvdi-storage-agent:<version>`. With the image already present TrueNAS
does not need to pull it from the registry.

### 12.2 Install the Custom App

1. **Portal → Agenci → Nowy agent** (Agents → New agent): a name (e.g. `TrueNAS STUDENT2`), kind **Agent katalogów
   TrueNAS** → create and issue the code. The portal shows the code once, with the ready environment variables.
   Without access to the portal: `cd /opt/campusvdi && sudo docker compose exec api dotnet CampusVdi.Api.dll
   connector-create "TrueNAS STUDENT2" --kind storage-truenas`.
2. **TrueNAS → Apps → Discover Apps → ⋮ → Install via YAML** (name e.g. `campusvdi-agent`). Paste
   `deploy/truenas/storage-agent-app.yaml` (in `/opt/campusvdi` on the portal server) and change the values marked
   `CHANGE`:
   - `image:` — the tag of the image you loaded (`ghcr.io/franeksoft/campus-vdi-manager/campusvdi-storage-agent:<version>`),
   - `CAMPUSVDI_AGENT__Agent__JoinCode` — the code from step 1,
   - `CAMPUSVDI_AGENT__Agent__HostName` — the name shown in the portal,
   - `CAMPUSVDI_AGENT__Storage__BasePath` and the mount paths — the data set with the folders, **the same path** inside
     the container,
   - `CAMPUSVDI_AGENT__Storage__AllowedGids__0` — the value of `Accounts:GidNumber`,
   - the path of the identity data set (mounted at `/var/lib/campusvdi-agent`).

   If TrueNAS does not trust the portal's certificate (university CA), mount the CA file and set
   `CAMPUSVDI_AGENT__Agent__PortalCaCertificateFile` (commented example in the YAML).
3. Start the app. In **Agenci** the agent appears *Online* with its `storage.*` capabilities, checks (base folder,
   process permissions, ACL) and telemetry. The code is used up — remove it from the YAML.
4. **Ustawienia → Katalogi** (Settings → Folders): provider **Agent TrueNAS (Custom App)**; base path = the same as in
   the agent; restart the services from the portal. The `storage` health check compares the portal's and the agent's
   base paths.
5. Check: create a test account — the folder `/mnt/STUDENT2/<user>` has owner `uidNumber:gidNumber` and mode 700
   (`ls -ln /mnt/STUDENT2` on TrueNAS); lock and unlock the folder from the portal.

The container runs as root with **only** the capabilities `CHOWN`, `FOWNER` and `DAC_OVERRIDE`, a read-only root file
system, `no-new-privileges`, no ports and CPU/memory limits — all set in the YAML.

**Quotas:** a ZFS user quota needs `/dev/zfs` and the `zfs` command, which the Custom App container does not have. With
`Storage:Agent:RequireQuota = false` (default) the portal skips the quota and logs a warning; with `true` the folder step
of provisioning fails. Set quotas on TrueNAS itself if you need them.

### 12.3 Update and troubleshooting

- **Update:** load the new container package (§12.1) and change the image tag in the app's YAML. The identity stays in
  its data set.
- **Reinstall or move:** **Agenci** → new code (the old key stops working once the agent is disabled or deleted), new
  code in the YAML — the agent registers again.
- **Revoke:** **Agenci** → disable (requests refused at once) or delete.
- Logs: TrueNAS → Apps → campusvdi-agent → Logs.

| Symptom | Cause |
|---|---|
| `Registration refused (kind_mismatch)` | code issued for an AD connector — issue a code for "Agent katalogów TrueNAS" |
| `Registration refused (invalid_registration)` | code already used or older than 24 hours |
| `storage.basePath` not OK | data set not mounted at the same path, or the path contains a symbolic link |
| `owner_mismatch` when creating | a folder with that name belongs to another UID — check by hand, the agent will not take it over |
| `value_not_allowed` | `Accounts:GidNumber` not in the agent's `AllowedGids`, mode not in `AllowedModes`, or UID below `MinId` |
| `storage` health check: different path | the portal's `Storage:BasePath` ≠ the agent's `Storage__BasePath` |
