# Mail: SMTP, Microsoft 365 (OAuth2) and Microsoft Graph

This document describes how to configure mail from the portal and, above all, what the university's Microsoft 365
administrators need to prepare. Microsoft's requirements were checked against Microsoft's documentation in October
2026 — sources are listed at the end. **Confirm the first setup at every site with a test message.**

## 1. How the portal sends mail

- Messages to students (new account with initial password, expiry reminder, account expired) go to a **queue** in the
  same transaction as the change that caused them. The content is encrypted with the portal's Data Protection keys;
  the initial password exists only in that encrypted content and disappears once the message is sent (or cancelled).
- A background job (every `Jobs:MailDispatchSeconds` = 60 s) sends pending messages in batches
  (`Mail:Queue:BatchSize`). A transient error → retry after `RetryBaseSeconds` × 2^(attempt−1), at most
  `RetryMaxMinutes`; after `MaxAttempts` attempts the state is **Błąd** (Error) with an audit entry `mail.failed`. A
  recipient rejection (5xx) ends the delivery at once.
- **Poczta → Kolejka poczty** (Mail → Mail queue) shows recipient, subject, state, attempts and the last server
  response (never the content). An administrator can retry, cancel and send now (`mail.manage`, audit `mail.retry` /
  `mail.cancel`). Helpdesk and Auditor can view it (`mail.read`).
- Sent and cancelled messages are deleted after `Mail:Queue:KeepDays` days (the recipient address is personal data).

## 2. Choosing the provider (`Mail:Provider`)

| Value | When | Notes |
|---|---|---|
| `Smtp` + `Auth = OAuth2Microsoft365` | **Microsoft 365 — the standard choice** | `smtp.office365.com:587`, STARTTLS, an Entra ID application with `SMTP.SendAsApp`. Needs SMTP AUTH enabled for the mailbox. |
| `Graph` | Microsoft 365 when SMTP AUTH is (or will be) disabled | Microsoft Graph `sendMail`, permission `Mail.Send`; no SMTP AUTH. Attachments below 3 MB in total. |
| `Smtp` + `Auth = Password` | the university's own mail server (Postfix, Exchange on-premises) | user name + password (secret). **Not for Microsoft 365** — Basic auth for SMTP AUTH is being retired. |
| `Smtp` + `Auth = None` | an internal relay that accepts the portal's IP address | |
| `Fake` | demo mode | messages stay in memory |
| `None` | default outside demo mode | mail off; messages wait in the queue and go out once a provider is configured |

The provider is chosen explicitly and independently of demo mode. All settings except secrets are changed under
**Ustawienia → Poczta** (Settings → Mail) without a restart; the **Poczta** page shows the state and configuration
problems, and the setup wizard has a *Poczta* step.

**Recommendation:** with Microsoft 365 start with **SMTP + OAuth2** (fewest changes in Exchange, the same sender
mailbox as before). If the Microsoft 365 administrators disable SMTP AUTH across the organisation, or a security
policy (security defaults) blocks it, choose **Graph** — the path Microsoft is investing in, while SMTP AUTH is being
restricted step by step (§6).

## 3. Microsoft 365 — preparing the Entra ID application (shared by SMTP OAuth2 and Graph)

Done by the university's Entra ID / Exchange Online administrator.

1. **Register the application** — Entra admin center → *App registrations* → *New registration*, e.g.
   `CampusVDI Manager – mail`, "Accounts in this organizational directory only". Note the **Application (client) ID**
   and the **Directory (tenant) ID**. [1]
2. **Application credential** — *Certificates & secrets*:
   - preferably a **certificate** (upload the public key `.cer`/`.pem`/`.crt`; the portal gets a PFX with the private
     key); Microsoft advises against secrets in production; [5]
   - or a **client secret** — valid for at most 24 months, less than 12 recommended; put the expiry date in your
     calendar. [5]
3. **API permission**:
   - for **SMTP OAuth2**: *API permissions* → *Add a permission* → tab *APIs my organization uses* → **Office 365
     Exchange Online** → *Application permissions* → **SMTP.SendAsApp**; [1]
   - for **Graph**: *Microsoft Graph* → *Application permissions* → **Mail.Send**, but see step 6 (restricting it to
     one mailbox); [3][4]
   - then **Grant admin consent** for the tenant. [1]
4. **Service principal in Exchange Online** (SMTP OAuth2 only; for Graph with RBAC see step 6). In PowerShell:
   ```powershell
   Install-Module -Name ExchangeOnlineManagement
   Connect-ExchangeOnline -Organization <tenantId>
   # OBJECT_ID = the Object ID from Entra → Enterprise applications → (application) → Overview.
   # NOT the Object ID from App registrations — that mistake ends in an authentication error.
   New-ServicePrincipal -AppId <APPLICATION_ID> -ObjectId <OBJECT_ID>
   Get-ServicePrincipal | fl     # Identity is needed below
   ```
   [1]
5. **Access to the sending mailbox** (e.g. `vdi@example.edu` — a licensed or shared mailbox):
   ```powershell
   Add-MailboxPermission -Identity "vdi@example.edu" -User <SERVICE_PRINCIPAL_IDENTITY> -AccessRights FullAccess
   # Only when Mail:From differs from the sign-in mailbox (Mail:Microsoft365:Mailbox):
   Add-RecipientPermission -Identity "sender@example.edu" -Trustee <SERVICE_PRINCIPAL_IDENTITY> -AccessRights SendAs
   ```
   Without *Send As* Exchange rejects a message with another sender (NDR `5.7.60`). [1][2]
6. **Restricting the application to one mailbox (Graph)** — `Mail.Send` granted in Entra alone allows sending as
   *any* user of the tenant. Microsoft replaced *Application Access Policies* with **RBAC for Applications** in
   Exchange Online ("Don't create new App Access Policies"): [4][6]
   ```powershell
   New-ServicePrincipal -AppId <APPLICATION_ID> -ObjectId <OBJECT_ID> -DisplayName "CampusVDI Manager"
   New-ManagementScope -Name "CampusVDI-mail" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'vdi@example.edu'"
   New-ManagementRoleAssignment -App <APPLICATION_ID> -Role "Application Mail.Send" -CustomResourceScope "CampusVDI-mail"
   Test-ServicePrincipalAuthorization -Identity <APPLICATION_ID> -Resource vdi@example.edu
   ```
   Then **remove** the `Mail.Send` consent granted in Entra (permissions from Entra and Exchange add up); the changes
   can take 30 minutes to 2 hours to apply. [4]
7. **SMTP AUTH for the mailbox** (SMTP OAuth2 only) — in tenants created after January 2020 SMTP AUTH is disabled by
   default: [2][7]
   ```powershell
   Set-CASMailbox -Identity vdi@example.edu -SmtpClientAuthenticationDisabled $false
   Get-CASMailbox -Identity vdi@example.edu | Format-List SmtpClientAuthenticationDisabled
   ```
   The mailbox setting wins over the organisation setting (`Set-TransportConfig -SmtpClientAuthenticationDisabled`). [7]
   **Security defaults:** Microsoft's documentation says SMTP AUTH is disabled while *security defaults* are on and
   must be turned off to use it; the page makes no exception for OAuth. If the university uses security defaults
   (rather than Conditional Access policies), choose **Graph**. Likewise, an *authentication policy* blocking Basic
   auth for SMTP can block SMTP AUTH. [7]

## 4. Portal configuration

**Ustawienia → Poczta** (example values):

| Key | SMTP + OAuth2 | Graph |
|---|---|---|
| `Mail:Provider` | `Smtp` | `Graph` |
| `Mail:From` / `Mail:FromName` | `vdi@example.edu` / `IT Services – VDI` | same |
| `Mail:Smtp:Host` / `Port` / `Security` | `smtp.office365.com` / `587` / `StartTls` (465 is not supported by Microsoft 365 [2]) | — |
| `Mail:Smtp:Auth` | `OAuth2Microsoft365` | — |
| `Mail:Microsoft365:TenantId` | tenant GUID or `example.onmicrosoft.com` | same |
| `Mail:Microsoft365:ClientId` | Application (client) ID | same |
| `Mail:Microsoft365:Mailbox` | empty = `Mail:From` | same |
| `Mail:Microsoft365:CertificatePath` | e.g. `/run/secrets/mail_certificate.pfx` (or empty with a client secret) | same |

**Secrets** are entered in the portal (**Ustawienia → Poczta**, write-only fields): stored encrypted in the database,
never returned by the API; the audit log records only that they changed. Docker secret files still work as a fallback
(a value from the portal wins):

| Secret | Key in the portal | Fallback file in the container |
|---|---|---|
| SMTP password (`Auth = Password`) | `Mail:Smtp:Password` | `/run/secrets/smtp_password` |
| Application client secret | `Mail:Microsoft365:ClientSecret` | `/run/secrets/mail_client_secret` |
| PFX file password | `Mail:Microsoft365:CertificatePassword` | `/run/secrets/mail_certificate_password` |

The portal reads the secret on every use, so a change takes effect without a restart. The OAuth2 token is cached in
memory until it expires (about an hour), so the portal does not ask Entra ID for a token for every message.

**Verification:** **Poczta** page → *Wyślij wiadomość testową* (Send test message) to your own address. A server error is
shown verbatim (e.g. `SMTP 535: 5.7.3 Authentication unsuccessful`, `Microsoft Entra ID: invalid_client:
AADSTS7000215…`, `Microsoft Graph 403: ErrorAccessDenied…`), without secrets. The `mail` readiness check
(`/api/health/ready`) connects and authenticates without sending (result cached for a minute).

Common errors:

| Symptom | Cause |
|---|---|
| `535 5.7.3 Authentication unsuccessful` | missing `New-ServicePrincipal` / `Add-MailboxPermission`, wrong ObjectId (from App registrations instead of Enterprise applications), SMTP AUTH disabled for the mailbox, security defaults |
| `AADSTS7000215` / `AADSTS700027` | wrong or expired client secret / certificate |
| `AADSTS65001` | no admin consent |
| `5.7.60 … send as this sender` | `Mail:From` differs from the mailbox and *Send As* is missing |
| Graph `403 ErrorAccessDenied` | no `Mail.Send`, mailbox outside the RBAC scope, RBAC changes not yet propagated |

## 5. Exchange Online limits

For commercial plans: 30 messages per minute and 10,000 recipients per day per mailbox (no separate table for
Education plans was found — check at the site). When importing several hundred accounts the queue sends in batches
every minute (`BatchSize` 20 by default), and messages rejected because of the limit are retried. Exchange Online is
not meant for bulk mailing. [8]

## 6. Retirement of Basic auth for SMTP AUTH

Microsoft announced (Exchange Team blog, 27 January 2026) that from the end of December 2026 Basic auth for SMTP AUTH
is disabled by default in existing tenants (it can be re-enabled), and new tenants do not have it; the final shut-off
date will be announced in the second half of 2027. This replaced the earlier schedule (from March 2026). **OAuth2 is
not affected**, but Microsoft's direction is away from SMTP AUTH — hence the `Graph` provider as the fallback path.
Check the current state of the announcement before deployment. [9][10]

## 7. Limitations

- Graph: attachments below 3 MB in total per request; larger ones would need an upload session — not implemented, the
  portal treats such a message as a permanent error. Keep the PDF guide below 2 MB. [3]
- Graph sends the HTML version only; SMTP sends HTML and plain text.
- National clouds (e.g. GCC High): `Mail:Microsoft365:Instance` and `GraphEndpoint` (read-only, from the
  configuration).

## 8. Message templates

- The messages `account-created`, `account-expiring`, `account-expired`, `password-reset` (and `test`) have an HTML
  version (table-based responsive layout, inline styles, logo as `cid:logo`) and a plain-text version, in Polish and
  English.
- The provisioning profile selects the language (**Kursy → Profile → Język wiadomości**, Courses → Profiles → Message
  language): Polish, English or both in one message (Polish first, subject "Polish / English"). An account without a
  profile gets the message in Polish. The same language is the default on the password sheets.
- The header and footer show the university name from `Horizon:OrganizationName` (the same as on the sheets).
- **Szablony** (Templates) in the menu: preview every message in every language with sample data (no real accounts
  or passwords).
- A password reset (helpdesk, lecturer) can send the new password by e-mail instead of showing it on screen; the
  password then exists only in the encrypted queue.

## Sources

1. Authenticate an IMAP, POP or SMTP connection using OAuth — https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth
2. How to set up a multifunction device or application to send email using Microsoft 365 — https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365
3. user: sendMail (Microsoft Graph v1.0) — https://learn.microsoft.com/en-us/graph/api/user-sendmail?view=graph-rest-1.0 ; fileAttachment — https://learn.microsoft.com/en-us/graph/api/resources/fileattachment?view=graph-rest-1.0 ; large attachments — https://learn.microsoft.com/en-us/graph/outlook-large-attachments
4. Role Based Access Control for Applications in Exchange Online — https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac
5. Add and manage application credentials in Microsoft Entra ID — https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials
6. New-ApplicationAccessPolicy — https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/new-applicationaccesspolicy
7. Enable or disable SMTP AUTH in Exchange Online — https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission
8. Exchange Online limits — https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits
9. Updated Exchange Online SMTP AUTH Basic Authentication Deprecation Timeline (27 Jan 2026) — https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835
10. Exchange Online to retire Basic auth for Client Submission (SMTP AUTH) (2024) — https://techcommunity.microsoft.com/blog/exchange/exchange-online-to-retire-basic-auth-for-client-submission-smtp-auth/4114750
