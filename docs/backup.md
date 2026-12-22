# Backup and restore

Scripts (in `/opt/campusvdi`): `deploy/scripts/backup-db.sh` (backup), `deploy/scripts/restore-db.sh` (restore),
`deploy/scripts/test-backup-restore.sh` (restore test). Schedule: `deploy/systemd/campusvdi-backup.{service,timer}`.

## 1. What a backup contains — and why the keys matter as much as the database

One run = **one file** `campusvdi-<UTC time>.tar` (or `.tar.age` / `.tar.gpg` when encrypted) + a `.sha256` checksum
file. Inside is a directory with:

| File | Content | Why |
|---|---|---|
| `database.dump` | `pg_dump -Fc` of the portal database (consistent snapshot, services keep running) | all portal data |
| `keys.tar` | the `dpkeys` volume (`/keys`): the **Data Protection** key ring and the **connector CA** (`/keys/connector-ca`) | see below |
| `env` | copy of `.env` | start parameters (ports, images, database name) |
| `secrets.tar` | the `secrets/` directory (including the database password) | starting the database and services |
| `certs.tar` | `deploy/certs/` (portal TLS certificate with key, trusted CAs of the backend) | WAF / LDAPS |
| `globals.sql` | PostgreSQL roles (`pg_dumpall --globals-only --no-role-passwords`) | for information, not restored |
| `manifest.json` | time, host, portal version, PostgreSQL version, migration version (`VersionInfo`), database size, connector CA fingerprint, row counts, size and SHA-256 of every file | verification at restore |
| `SHA256SUMS` | checksums of the files | `sha256sum -c` |

**A database without the keys is only half a backup.** Encrypted with the Data Protection keys are: secrets entered in
the portal (LDAPS password, Events DB password, TrueNAS SSH key, Microsoft 365 secret), initial passwords in the mail
queue and in import rows, and passwords in connector jobs. Restored with a different key ring, the portal cannot
decrypt them — you would have to enter the secrets again, and unsent passwords are lost. The same volume holds the
**private connector CA**: losing it means registering every connector and agent again (new codes, new certificates).
So the script always copies both together: first the database, then the keys (keys are only ever added, so the key
set is always a superset of what the database needs).

You can leave out `.env`, `secrets/` or `deploy/certs/` (`--no-env`, `--no-secrets`, `--no-certs`), e.g. when the server
configuration is restored from another source. The database and the keys are always included.

Backups do **not** include user data on TrueNAS or the file server (that is a separate backup system) or the Docker
images (they come from the installation bundle).

## 2. Running a backup by hand

```bash
cd /opt/campusvdi
sudo campusvdi backup                       # to /var/backups/campusvdi
sudo campusvdi backup --dir /mnt/backup/cvdi --keep-daily 14
sudo campusvdi backup --help                # all options
```

Requirements: a running `db` container and an existing `api` container (the keys are copied through
`--volumes-from`). The database password never appears in any command — `pg_dump` runs inside the `db` container over
the local socket. The backup directory has mode `0700` and the files `0600` (they contain secrets). Only one backup
runs at a time (`flock`).

Exit codes: `0` success, `1` error (no backup), `2` invalid options or configuration, `3` the local backup exists but
the remote copy failed.

An upgrade makes the same kind of backup before every upgrade, with file names starting with `pre-upgrade-`
([deployment-guide.md](deployment-guide.md) §5).

## 3. Schedule

### systemd (recommended)

The short way: `sudo campusvdi auto-backup on --at 01:00` (from 0.11.5). It installs and enables the timer below.

```bash
cd /opt/campusvdi
sudo install -d -m 700 /etc/campusvdi
sudo install -m 600 deploy/systemd/backup.env.example /etc/campusvdi/backup.env   # settings, see §4–§6
sudo cp deploy/systemd/campusvdi-backup.service deploy/systemd/campusvdi-backup.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now campusvdi-backup.timer
systemctl list-timers campusvdi-backup.timer             # next run
sudo systemctl start campusvdi-backup.service            # back up now
journalctl -u campusvdi-backup -n 50                     # log
```

The timer runs daily at 01:00 (with up to 10 minutes of random delay), `Persistent=true` — a run missed while the
server was off runs after start-up. Another time: `sudo systemctl edit campusvdi-backup.timer` (`[Timer]` →
`OnCalendar=`). If you installed somewhere other than `/opt/campusvdi`, adjust `ExecStart` and `WorkingDirectory` in the
service.

### cron (alternative)

```cron
# /etc/cron.d/campusvdi-backup
0 1 * * * root . /etc/campusvdi/backup.env; export BACKUP_DIR BACKUP_KEEP_DAILY BACKUP_KEEP_WEEKLY BACKUP_AGE_RECIPIENTS BACKUP_GPG_PASSPHRASE_FILE BACKUP_REMOTE; /opt/campusvdi/deploy/scripts/backup-db.sh >> /var/log/campusvdi-backup.log 2>&1
```

**Why not a `backup` container in compose:** copying the keys, stopping services during a restore and copying
`.env`/`secrets/` need access to the Docker socket (`/var/run/docker.sock`) — a container with that access is in
practice root on the host, running all the time. A host job that runs once a day is safer.

## 4. Encryption

**Unencrypted, a backup file contains every secret of the portal** (Data Protection keys, database password, TLS key)
and students' personal data — protect it like the server itself (administrators only, encrypted media, controlled
location). Encrypt it, especially for copies leaving the server.

**age** (recommended; `sudo apt install age`): the server has only the **public** key; the private key is kept off the
server (password safe, printout in a sealed envelope) — a compromised server does not expose old backups.

```bash
age-keygen -o campusvdi-backup.key        # ON THE ADMINISTRATOR'S WORKSTATION, not on the server; prints "Public key: age1..."
echo "age1...." | sudo tee /etc/campusvdi/backup-recipients.txt   # several keys allowed (several administrators)
# /etc/campusvdi/backup.env:  BACKUP_AGE_RECIPIENTS=/etc/campusvdi/backup-recipients.txt
```

**gpg --symmetric** (when age is not available): the passphrase in a `0600` file (`BACKUP_GPG_PASSPHRASE_FILE`), never on
the command line. Keep the passphrase off the server as well — without it the backup is useless.

```bash
sudo sh -c 'umask 077; openssl rand -base64 32 > /etc/campusvdi/backup-passphrase'
# /etc/campusvdi/backup.env:  BACKUP_GPG_PASSPHRASE_FILE=/etc/campusvdi/backup-passphrase
```

With encryption the archive is streamed straight into `age`/`gpg`; unencrypted parts exist only briefly in a `0700`
working directory and are deleted at the end.

## 5. Rotation

`BACKUP_KEEP_DAILY` (default 7) — the newest backup of each of the last N days; `BACKUP_KEEP_WEEKLY` (default 4) — the
newest backup of each of the last M ISO weeks. The backup from the current run is never deleted; a failed run creates
no file, so it cannot push out good backups. Safety backups made before a restore (`safety/`) rotate separately: the
newest 3. `--no-rotate` disables deletion.

Backup retention is part of personal-data retention (see §11).

## 6. Off-server copy

`BACKUP_REMOTE` (or `--remote`):

- an absolute path — a mounted share (NFS/SMB, e.g. `/mnt/backup/campusvdi`): the file and `.sha256` are copied with
  `cp`;
- `user@host:/directory/` — `rsync` over SSH (or `scp` when rsync is missing) with the key of the user running the
  backup (root under systemd/cron): `sudo ssh-keygen -t ed25519`, the public key into `authorized_keys` on the
  target, the first connection by hand (`sudo ssh user@host`) to record the host key.

The script does not rotate the remote target — set retention on the target (e.g. ZFS snapshots or a NAS policy). A
failed remote copy = exit code `3`, `result: remote_failed` in the status file and a warning in the portal.

## 7. Monitoring

Every run writes `BACKUP_DIR/last-backup.json` and a copy in `deploy/backup-status/last-backup.json` (mounted
read-only into the `api`/`worker` containers as `/backup-status`; the backup directory itself is never visible to the
containers):

```json
{ "finishedAt": "2026-10-11T01:00:42Z", "result": "success", "message": "", "bundle": "campusvdi-20261011T010000Z.tar.age",
  "sizeBytes": 1048576, "encryption": "age", "durationSeconds": 42, "remote": true,
  "lastSuccessAt": "2026-10-11T01:00:42Z", "lastSuccessBundle": "campusvdi-20261011T010000Z.tar.age", "lastSuccessSizeBytes": 1048576 }
```

`result`: `success` | `failed` (with the step where it stopped) | `remote_failed`. The portal shows the state to
administrators on the **System** card of the dashboard (`GET /api/v1/system/backup`, permission `settings.manage`): the
last successful backup and its size, and in red an error, a missing backup or a backup older than
`Backup:MaxAgeHours` (default 48 h). File path: `Backup:StatusFile` (default `/backup-status/last-backup.json`).
External monitoring can read the same file or the state of the `campusvdi-backup.service` unit.

## 8. Restoring on the same server

```bash
cd /opt/campusvdi
sudo ./deploy/scripts/restore-db.sh --verify-only /var/backups/campusvdi/campusvdi-20261011T010000Z.tar.age \
  --age-identity ~/campusvdi-backup.key                  # only checks: checksums, versions, content
sudo ./deploy/scripts/restore-db.sh /var/backups/campusvdi/campusvdi-20261011T010000Z.tar.age --age-identity ~/campusvdi-backup.key
```

The script:

1. checks the file's `.sha256` and the checksums of every part (decrypting `.age` / `.gpg`);
2. **refuses** a backup from a newer portal version than the one installed, or from a newer PostgreSQL (`--force`
   overrides) — first install the backup's portal version or a newer one;
3. shows what it will restore and asks you to type `RESTORE` (`--yes` for automation);
4. makes a **safety backup** of the current state in `BACKUP_DIR/safety/` (`--no-safety-backup` skips it);
5. stops `api` and `worker`, restores the key volume (with the connector CA), drops and re-creates the database,
   loads the dump (`pg_restore --single-transaction`), checks the migration version, the CA fingerprint and the row
   counts from the manifest;
6. optionally restores files: `--with-env`, `--with-secrets` (the database role password is then set to the restored
   one), `--with-certs` (restarts `waf`), `--with-files` = all three. By default the server's files stay unchanged;
7. starts the stack and waits until the API is ready (`healthcheck --ready`, `--timeout`); `--no-start` leaves the
   services stopped. At start the API runs any missing migrations if the installed version is newer than the backup.

Exit codes: `0` restored, `1` error (the message names the safety backup to roll back to), `2` refused or invalid
options (nothing changed), `4` restored but the API did not report ready (e.g. connector still offline —
`sudo docker compose logs api`).

After the restore: user sessions stay valid (same keys), connectors and agents reconnect without registering again
(same CA). Changes made between the backup and the restore are lost — check AD for accounts created in that period
(the drift report, *Rozbieżności*).

To go back after an upgrade, restore the `pre-upgrade-…` backup the same way, after reinstalling the previous bundle
([deployment-guide.md](deployment-guide.md) §5.1).

## 9. Restoring on a new server (server failure)

1. A new Ubuntu VM with Docker as in [deployment-guide.md](deployment-guide.md) §3.1.
2. The portal **in the same or a newer version** than the backup (`portalVersion` in the manifest;
   `restore-db.sh --verify-only` shows it): unpack the installation bundle and install it (`sudo ./campusvdi.sh install`,
   [deployment-guide.md](deployment-guide.md) §3.2).
3. Copy the backup file and the decryption key to the server (e.g. `scp`), then:

   ```bash
   cd /opt/campusvdi
   # the freshly installed portal is empty; the backup overwrites .env, passwords and the certificate
   sudo ./deploy/scripts/restore-db.sh --with-files --age-identity ~/campusvdi-backup.key campusvdi-....tar.age
   ```

   `--with-files` restores `.env`, `secrets/` and the certificates from the backup; the database role password is set
   to the one from the backup, and `docker compose up -d` applies the restored `.env`.
4. Point DNS / the portal's IP address to the new server (connectors connect by the name in `Connector:PublicUri`).
5. Set up the backup schedule on the new server (§3) and make the first backup by hand.

## 10. Restore test

```bash
./deploy/scripts/test-backup-restore.sh            # builds the images, about 5–10 min
./deploy/scripts/test-backup-restore.sh --no-build # with existing images, about 3 min
```

The test runs in a **separate compose project** `cvdi-backuptest` (its own working directory, ports 38080/38443 —
`TEST_HTTP_PORT`/`TEST_HTTPS_PORT`), never on the installed portal. It: starts a demo portal with data → a secret in
the portal and an agent (initialises the connector CA) → backup (encrypted with age when `age` and `age-keygen` are
installed) → checks the status and `GET /api/v1/system/backup` → a corrupted backup must be refused → **deletes
everything** (containers, volumes, `.env`, `secrets/`, certificates) and starts a new empty portal with another
database password → `restore-db.sh --with-files` → asserts sign-in, the same SSH public key (secret decrypted with the
restored keys), unchanged connector CA fingerprint, migration version, row counts of key tables, the agent from before
the failure in the list, and that the restored database password works.

Recommendation: on the university's server do a **test restore** once a quarter (e.g. on a separate VM as in §9) and
record it in the change log.

## 11. Personal data (GDPR)

Backups contain students' personal data (name, student number, e-mail, audit log). The backup retention
(`BACKUP_KEEP_DAILY`/`BACKUP_KEEP_WEEKLY` and the remote target's retention) extends how long data deleted from the
portal (`RetentionDays`, `Audit:RetentionDays`) actually exists — include it in the record of processing activities and
agree it with the university's data protection officer. Default: about 4 weeks at most. Off-server copies only on the
university's media and locations, encrypted (§4).
