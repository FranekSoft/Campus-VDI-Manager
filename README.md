# CampusVDI Manager

CampusVDI Manager is a self-hosted web portal for IT departments that run **Omnissa Horizon** VDI, built for
universities. It manages student accounts in Active Directory, their home folders and the file servers behind them,
and records every operation in an audit log.

- **Accounts:** CSV import of class lists, initial passwords by e-mail or as printed sheets, validity dates with
  automatic expiry, groups for desktop pools.
- **Storage:** home folders on TrueNAS SCALE, free-space monitoring of file servers with a forecast and e-mail alerts.
- **Reports and cleanup:** account activity, storage usage per user, orphaned folders; unused accounts are closed only
  in reviewed and approved campaigns.

**Using CampusVDI Manager is free of charge, also in companies, universities and public institutions**, on any number
of installations. This repository distributes ready-made packages and documentation; the source code is not published
here.

## Components

| Component | What it does | Where it runs |
|---|---|---|
| **Portal** | web interface, API, background jobs, database and web application firewall, as containers | Ubuntu Server with Docker |
| **CampusVDI Connector** | carries out Active Directory work and reads Windows file servers for the portal | Windows Server in the domain |
| **Storage agent for Windows** | reports folder sizes and free space, read-only | the Windows file server itself |
| **Storage agent for Linux / TrueNAS** | creates and locks home folders on the storage server | Ubuntu storage server, or TrueNAS SCALE as a Custom App |

The connector and the agents only open outbound HTTPS connections to the portal; nothing listens on those servers.
You need the portal and the connector; the agents are optional.

## Download

Releases are on the [Releases](https://github.com/FranekSoft/Campus-VDI-Manager/releases) page. Each release contains:

| File | Content |
|---|---|
| `campusvdi-<version>.tar.gz` (+ `.sha256`) | offline installation bundle: portal images, configuration, documentation and all agent packages |
| `campusvdi-online-<version>.tar.gz` | the same without the images: the server pulls them from the registry |
| `prepare-ad.ps1` | Active Directory preparation script |
| `campusvdi-connector-<version>-win-x64.msi` | CampusVDI Connector for Windows Server |
| `campusvdi-storage-agent-windows-<version>-win-x64.msi` | read-only agent for a Windows file server: storage usage and free space |
| `campusvdi-storage-agent-<version>-linux-x64.tar.gz` | storage agent for the CampusVDI storage server |
| `campusvdi-storage-agent-<version>-container.tar.gz` | storage agent image for TrueNAS SCALE (Custom App) |
| `README.md`, `THIRD-PARTY.md`, `PACKAGES.txt`, `IMAGES.txt`, `SHA256SUMS.txt` | readme, third-party notices, package and image versions, checksums |

Every package has its own version, independent of the portal version. With the offline bundle the portal server needs
no internet access: everything is in the bundle.

### Container images

The images are public, no account needed:

```bash
docker pull ghcr.io/franeksoft/campus-vdi-manager/campusvdi-api:<version>
docker pull ghcr.io/franeksoft/campus-vdi-manager/campusvdi-worker:<version>
docker pull ghcr.io/franeksoft/campus-vdi-manager/campusvdi-web:<version>
docker pull ghcr.io/franeksoft/campus-vdi-manager/campusvdi-storage-agent:<agent version>
```

Install with the online bundle rather than from the images alone: it brings the compose file, the web application
firewall rules and the scripts, and pulls every image by its digest.

## Installation in three steps

Requirements: Ubuntu Server 24.04 LTS (x86_64, 2 vCPU, 4 GB RAM, 30 GB disk) with Docker Engine and the compose
plugin, a DNS name for the portal, and a Windows Server 2016+ in the domain for the connector.

**1. Prepare Active Directory** (domain controller or Windows with RSAT AD, Windows PowerShell 5.1):

```powershell
Invoke-WebRequest https://github.com/FranekSoft/Campus-VDI-Manager/releases/latest/download/prepare-ad.ps1 -OutFile prepare-ad.ps1
.\prepare-ad.ps1 -ListOu
.\prepare-ad.ps1 -ServerName vdi-portal.example.edu -Path 'OU=CampusVDI,OU=Services,DC=example,DC=edu' -ConnectorHost SRV-CONN01
```

This creates the portal role groups and the connector's service account and writes `answers.env`.

**2. Install the portal** (Linux server; copy `answers.env` next to `install.sh`):

```bash
sha256sum -c campusvdi-<version>.tar.gz.sha256
tar xzf campusvdi-<version>.tar.gz && cd campusvdi-<version>
cp ~/answers.env .
sudo ./install.sh --check
sudo ./install.sh
```

**3. Install the connector** (Windows server in the domain), with the join code from
`/opt/campusvdi/connector-join-code.txt`:

```powershell
msiexec /i campusvdi-connector-<version>-win-x64.msi /qn SERVICEUSER="EXAMPLE\gmsa-cvdi$" JOINCODE="<join code>"
```

Then download the AD delegation script from the portal, review it and run it on a domain controller. Upgrades:
`sudo ./upgrade.sh` from a newer bundle — it backs up the database first.

## Documentation

| Document | Content |
|---|---|
| [Deployment guide](docs/deployment-guide.md) | the three steps in detail, upgrade and the way back, agent packages, configuration, reports, account cleanup |
| [Connector](docs/connector-install.md) | CampusVDI Connector on a Windows server in the domain |
| [Permissions in AD](docs/ad-delegation.md) | service account and delegation |
| [Backup and restore](docs/backup.md) | nightly backup, restore, moving to a new server |
| [WAF and certificate](docs/waf.md) | TLS certificate and web application firewall |
| [Mail with Microsoft 365](docs/mail-m365.md) | sending messages to students |
| [CSV format](docs/csv-format.md) | importing student lists |
| [UID/GID](docs/uid-gid.md) | consistent identifiers for NFS and Linux desktops |
| [Windows file-server agent](docs/windows-storage-agent.md) | read-only agent on the Windows file server |
| [TrueNAS](docs/truenas-setup.md) | home folders on TrueNAS SCALE |

## Licence

CampusVDI Manager is released under the [MIT License](LICENSE).

Third-party components and their licences are listed in [THIRD-PARTY.md](THIRD-PARTY.md), which is also part of every release.
