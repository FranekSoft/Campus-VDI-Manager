# CampusVDI Manager — documentation

Documentation for administrators who install and run CampusVDI Manager. Start with the deployment guide.

| Document | Content |
|---|---|
| [Deployment guide](deployment-guide.md) | the three installation steps (Active Directory, portal server, connector), upgrade and the way back, agent packages, first configuration, reports, free-space monitoring, account cleanup, maintenance |
| [Connector](connector-install.md) | installing CampusVDI Connector on a Windows server in the domain, helpdesk scripts, file-server access for reports |
| [Permissions in AD](ad-delegation.md) | the connector's service account and the delegation of rights |
| [Backup and restore](backup.md) | nightly backup, encryption, restore, moving to a new server |
| [WAF and certificate](waf.md) | TLS certificate and the web application firewall |
| [Mail with Microsoft 365](mail-m365.md) | sending messages to students over SMTP OAuth2 or Microsoft Graph |
| [CSV format](csv-format.md) | the student import file, password sheets |
| [UID/GID](uid-gid.md) | consistent identifiers for NFS and Linux desktops |
| [Windows file-server agent](windows-storage-agent.md) | read-only agent on the Windows file server: storage usage and free space without Backup Operators for the connector |
| [TrueNAS](truenas-setup.md) | home folders on TrueNAS SCALE: SSH wrapper or storage agent (Custom App) |

The portal opens in Polish; the language switch at the top of every page (**PL** / **EN**) changes it to English. The
documents quote menu items and buttons in Polish, with the English name in parentheses.

Examples use the domain `example.edu` (NetBIOS name `EXAMPLE`), the portal `vdi-portal.example.edu`, the domain
controller `dc01.example.edu` and the file server `fs01`. Replace them with your own values.
