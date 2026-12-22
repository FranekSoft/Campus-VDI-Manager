# WAF and TLS certificate

The portal is reachable only through the `waf` container (nginx + ModSecurity v3 + OWASP CRS 4):

```
client ──80──► waf: 301 → https
client ──443─► waf (TLS, ModSecurity/CRS) ──HTTP──► web (SPA, headers, /api) ──► api
```

## 1. Certificate

Files: `deploy/certs/portal.crt` (server certificate + intermediates) and `deploy/certs/portal.key` (key without a
passphrase), in `/opt/campusvdi`. The installer installs the certificate you choose during installation
([deployment-guide.md](deployment-guide.md) §3.2). To replace it later:

```bash
cd /opt/campusvdi
# PFX from the university CA / export from Windows (the password is asked for)
sudo ./deploy/scripts/import-cert.sh --pfx portal.pfx --host vdi-portal.example.edu

# PEM: certificate, key (may be encrypted — the script asks for the passphrase) and chain of intermediates
sudo ./deploy/scripts/import-cert.sh --cert portal.pem --key portal.key --chain intermediates.pem

# show the current certificate (validity, SAN, SHA-256 fingerprint)
./deploy/scripts/import-cert.sh --show
```

Before replacing anything the script checks: that key and certificate match, the validity period (warning below 30
days), the name or IP address in the SAN (`--host`; `--force` skips the check), the `serverAuth` EKU, and the presence
of intermediate certificates (the root is removed from the chain). The previous pair goes to `deploy/certs/backup/`,
and the `waf` container is restarted. The key gets owner `root`, group 101 (nginx in the container) and mode 640 —
hence `sudo`.

Delete the PFX file from the server once it is imported.

A temporary self-signed certificate (only until the real one arrives) is option 3 of the installer. Browsers show a
warning, and the connector host must trust it explicitly ([deployment-guide.md](deployment-guide.md) §4.1).

## 2. Settings (`.env`)

| Variable | Default | Meaning |
|---|---|---|
| `HTTP_PORT` / `HTTPS_PORT` | 80 / 443 | ports on the host (HTTP only redirects) |
| `WAF_SERVER_NAME` | `_` | host name served by the WAF |
| `WAF_MODE` | `On` | `On` blocks, `DetectionOnly` only logs (tuning) |
| `WAF_PARANOIA` | 1 | CRS paranoia level 1–4 (higher = more rules and more false positives) |
| `WAF_ANOMALY_INBOUND` | 5 | request anomaly score threshold (5 = block after one critical rule) |
| `WAF_TRUSTED_PROXY` | 127.0.0.1 | addresses of a load balancer in front of the portal that may set `X-Real-IP` |
| `WAF_OCSP_STAPLING` | off | `on` for a certificate from a public CA (needs access to the OCSP responder) |
| `WAF_IMAGE` | pinned version | the `owasp/modsecurity-crs` image (it comes with the bundle) |

After a change: `cd /opt/campusvdi && sudo docker compose up -d waf`.

Limits: a file upload 5 MB (CSV import), a whole request 6 MB, a request without files 1 MB; methods GET, HEAD, POST,
OPTIONS, PUT, PATCH, DELETE.

## 3. Rule exclusions

File `deploy/waf/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf`:

| Id | Path | Exclusion | Reason |
|---|---|---|---|
| 10000 | `/api/v1/auth/login` | field `password` not inspected by CRS | a password may contain any character; it only goes to an AD bind |
| 10001 | `/api/(connector\|agent)/register` | fields `csrPem` (and `csr`) | a PEM block triggers SQLi/RCE rules; `/api/agent` is the alias of the agent platform |
| 10002 | `/api/(connector\|agent)/(ping\|heartbeat\|renew\|jobs/)` | body not inspected | channel signed with the connector's / agent's key; script output, AD data, folder lists |
| 10003 | `/api/v1/accounts/password-sheet` | field `password` not inspected by CRS | PDF password sheet: the browser sends back the password shown once after creation/reset, the API only prints it; generated passwords contain `= # - ? @` |
| 10004 | `/api/v1/settings/secrets/{key}` | field `value` not inspected by CRS | secrets set in the portal: passwords with any characters and PEM/OpenSSH private keys; the value is only encrypted and stored |
| 10005 | `/api/v1/settings/test/{target}` | fields `values.Ldap:ServiceAccountPassword`, `values.HorizonEvents:Password`, `values.Storage:Ssh:PrivateKey` | "Test connection" with an unsaved password or key; the other fields (hosts, DNs, connection strings) are still inspected |

**Running scripts (`POST /api/v1/scripts/{name}/run`) — no exclusion.** Script arguments are arbitrary JSON values,
but typical helpdesk data passes CRS 4 (paranoia 1) unchanged: user names (`jdoe-2`), dates (`2026-10-01`), numbers and
flags, DNs with an escaped comma (`CN=Doe\, John,OU=…`), text with quotes and apostrophes (`O'Brien reported: "…"`),
UNC paths (`\\fs01\Users$\s123456`) and e-mail addresses. Fragments of SQL injection, XSS or shell commands
(`' UNION SELECT`, `<script>`, `; cat /etc/passwd`) are blocked — and should be: scripts do not accept such values
(patterns in the manifest), and the run page then shows an error. If the university adds a script that takes free text
which CRS rejects, make the exclusion cover only that path and that field
(`@streq /api/v1/scripts/<Name>/run` + `ARGS:json.parameters.<Field>`) with the next id (10006).

## 4. False positive — procedure

1. The user gets **403** (WAF page). In the log: `cd /opt/campusvdi && sudo docker compose logs waf | grep '"ruleId"'`
   (a ModSecurity audit entry in JSON with `uri`, `ruleId`, `data`).
2. If the traffic is legitimate: add a narrow exclusion (path + argument,
   `ctl:ruleRemoveTargetById=<id>;ARGS:json.<field>`) with the next id 100xx, describe it in your change log and run
   `sudo docker compose restart waf`.
3. While diagnosing you can switch to `WAF_MODE=DetectionOnly` (`sudo docker compose up -d waf`) — do not leave it
   that way.

## 5. Verification after deployment

```bash
python3 /opt/campusvdi/deploy/scripts/waf-smoke-test.py https://vdi-portal.example.edu --user jdoe --no-writes   # password asked for
```

The test checks the HTTP redirect, the security headers, blocking of SQL injection, XSS, path traversal, scanners and
oversized files, and that the main portal paths pass (sign-in with a "suspicious" password, lists, a profile with a DN,
a course, a multipart CSV import, a password sheet with a password full of symbols — expected 404 from the API for a
non-existent account, not 403 from the WAF — and script arguments with a DN, text and a UNC path — 404 for a
non-existent script).

Without `--no-writes` the test creates objects with the prefix `waf-smoke` — run it that way only on a test or demo
instance.
