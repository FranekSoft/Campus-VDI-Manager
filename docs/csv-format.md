# Student import file format (CSV / TXT)

> Import in the portal: **Importy → Nowy import** (Imports → New import). A template file can be downloaded on the
> import page. Uploading a file only **validates** the data (preview) — nothing changes in Active Directory until you
> run the import.

## 1. File

| Property | Supported |
|---|---|
| Extension | `.csv`, `.txt` |
| Encoding | UTF-8 (with or without BOM), UTF-16 with BOM, **Windows-1250** (the "CSV" export of a Polish Excel) — detected automatically |
| Separator | semicolon `;`, comma `,` or tab — detected from the header row (on a tie `;` wins) |
| Quotes | values containing the separator in double quotes: `"Smith; Jones"` |
| Size | at most **5 MB** and **2000 data rows** (split larger lists into several files) |
| Empty rows | skipped (also rows of separators only, typical for spreadsheets) |

The first row is the **header**. Column order does not matter. An unknown column rejects the whole file with the list of
unknown headers — so a typo in a header never silently loses data.

## 2. Columns

| Column | Other accepted headers | Required | Description |
|---|---|---|---|
| `first_name` | `imie`, `imię`, `given_name` | **yes** | first name |
| `last_name` | `nazwisko`, `surname` | **yes** | last name |
| `album_no` | `nr_albumu`, `nr albumu`, `album`, `indeks`, `nr_indeksu` | when the user name is built from the student number | letters and digits only, up to 32 characters; identifies a student who already has an account |
| `email` | `e-mail`, `mail`, `adres e-mail` | when the course profile sends the password by e-mail | the student's address |
| `course_code` | `kurs`, `kod_kursu`, `kod kursu`, `grupa_zajeciowa` | when no default course is selected (lecturer) | course code in the portal, e.g. `INF-VDI-2026Z` |
| `valid_to` | `wazne_do`, `ważne do`, `data_do`, `data_waznosci` | when the course has no default validity | last day the account is valid |
| `valid_from` | `wazne_od`, `ważne od`, `data_od` | no | first day of validity (default: today) |
| `username` | `login`, `user_name` | no | own user name instead of the pattern: lowercase letters, digits, `.` `_` `-`, up to 20 characters |
| `groups` | `grupy` | no | additional groups separated by `\|` — group name (CN) or full DN; **only** from the profile's list of additional groups |
| `quota_gb` | `quota`, `limit_gb` | no | folder quota in GB (1–10000), overrides the profile |

Headers are compared ignoring case and Polish diacritics (`Ważne do` = `wazne_do`).

**Dates:** `YYYY-MM-DD` (recommended), `DD.MM.YYYY`, `D.M.YYYY`, `DD/MM/YYYY`, `YYYY.MM.DD`; a time part added by a
spreadsheet (`2027-02-28 00:00:00`) is ignored. The account expires at the end of the `valid_to` day (time zone
Europe/Warsaw).

### Example (minimal)

```csv
album_no;first_name;last_name;email;course_code;valid_to
123456;Anna;Smith;123456@student.example.edu;INF-VDI-2026Z;2027-02-28
```

### Example (Excel, Polish headers, groups)

```csv
Nr albumu;Imię;Nazwisko;E-mail;Kod kursu;Ważne do;Grupy
123457;Łucja;Żółkiewska;123457@student.example.edu;INF-VDI-2026Z;28.02.2027;GG-VDI-GPU|GG-VDI-Matlab
```

## 3. Default course and profile

- On the import page you can choose a **default course** — it applies to rows without `course_code`. A course code in
  the row wins.
- The course's **provisioning profile** (**Kursy → Profile provisioningu**, Courses → Provisioning profiles) decides the
  user name pattern, fixed and allowed additional groups, maximum validity, whether e-mail is required ("Email"
  delivery) and the folder quota.
- A lecturer imports only into **their own** courses and sees only their own imports; an administrator sees all.

## 4. Validation result (preview)

Each row gets one result:

| Result | Meaning | What running the import does |
|---|---|---|
| **New** | the student has no account in the portal | creates the account (user name shown in the preview), adds it to groups, sets validity |
| **Existing** | the portal already has an account with this student number (or user name) in a course you can access | updates the validity (and groups) of the existing account |
| **Invalid** | at least one error (column + description) | the row is skipped |

Common row errors:

| Code | Description |
|---|---|
| `required` | no value in a required column |
| `invalid_date`, `invalid_email`, `invalid_album`, `invalid_number`, `invalid_username` | wrong format |
| `course_not_found` / `course_required` | unknown course (or someone else's) / no course |
| `in_past`, `beyond_profile_limit`, `from_after_to` | validity date in the past / beyond the profile limit / start after end |
| `email_required`, `album_required` | e-mail required by the delivery mode / student number required by the user name pattern |
| `group_not_allowed` | group not on the profile's list |
| `duplicate_in_file` | the same student number, e-mail or user name earlier in the file |
| `username_unavailable`, `directory_account_exists` | user name taken in the portal / an account with this user name already exists in AD (depending on `Accounts:ExistingAccountPolicy`) |
| `existing_in_other_course`, `account_deleted` | the student has an account in another lecturer's course / their account was deleted |

Whole-file errors: empty file, more than 5 MB, more than 2000 rows, no `first_name`/`last_name` columns, unknown
columns, unreadable file. When Active Directory is unavailable the user name check cannot run — try again.

## 5. Running the import

1. On the preview page **Wykonaj import** (Run import; two clicks — confirmation) queues the import
   (`POST /api/v1/imports/{id}/execute` with `{"confirm": true}`, permission `imports.run`; a lecturer only their own
   imports).
2. A background job picks queued imports every few seconds (`Jobs:ImportPollSeconds`) and runs the rows one by one,
   each in its own transaction:
   - **new** → account record and provisioning (AD, password, expiry, profile groups + groups from the `groups`
     column, folder with the quota from `quota_gb` or the profile, enabling, notification),
   - **existing** → extends the validity (when `valid_to` differs) and adds the groups from the `groups` column,
   - **invalid** → skipped.
3. Progress is shown live on the page (refreshed every 2 s).
4. **An interruption** (worker restart, failure) does not break the import: a row without a stored result runs again,
   and an account whose provisioning was interrupted continues from the unfinished step (no second account is
   created). The only exception: if the interruption falls exactly between the end of provisioning and storing the row
   result, the initial password (manual delivery) is lost — the row gets the error `password_unavailable` and you reset
   the password on the account page.
5. A failed row (e.g. file server outage) does not stop the import; the account stays in state *Błąd* (Error) and you
   can retry it from the account page.

### Report

`GET /api/v1/imports/{id}/report.csv` — UTF-8 with BOM, separator `;`. Columns: `line`, `result` (`created`, `updated`,
`unchanged`, `failed`, `pending`, `skipped`), `error`, `album_no`, `first_name`, `last_name`, `email`, `course_code`,
`username`, `valid_from`, `valid_to`, `groups`, `validation_errors`. Values starting with `= + - @` (or a tab) get a `'`
prefix — protection against formula injection in spreadsheets. The report **never** contains passwords.

### Initial passwords

- Profile with **e-mail** delivery: the password goes only into the message to the student; the portal does not keep
  it.
- Profile with **manual** delivery: the password is stored in the import row **encrypted** (ASP.NET Core Data
  Protection, the key ring shared by the API and the worker) only for a **single** download, in one of two forms (your
  choice — after downloading one, the other is gone):
  - **Pobierz kartki PDF** (Download PDF sheets) (`POST /api/v1/imports/{id}/credentials?format=pdf&lang=pl|en|plen`) —
    an A4 page of sheets to cut out, described below;
  - **Pobierz hasła startowe** (Download initial passwords) (`POST /api/v1/imports/{id}/credentials`, default
    `format=csv`) — CSV with the columns `line`, `album_no`, `first_name`, `last_name`, `username`,
    `initial_password`.

  In the same transaction the portal deletes the encrypted passwords. A second download is not possible (HTTP 409
  `credentials_unavailable`) — reset the account password if needed. A wrong `format` or `lang` (400) deletes nothing.
  The download is audited (`import.credentials.download` with the number of accounts, format and language — never the
  passwords); the response has `Cache-Control: no-store`.

### Password sheets (PDF)

A4 page, dashed cutting lines: **8 sheets per page** (2 × 4) in one language, **6** (2 × 3) bilingual. Each sheet
shows: the university name (setting **Horizon → Nazwa uczelni na kartkach**, `Horizon:OrganizationName`), first and
last name, course (code and name), user name (`sAMAccountName`) and UPN, the initial password in a monospaced font
with letter spacing (O/0 and l/1/I easy to tell apart), the server address (`Horizon:ClientUrl`; if empty, "the lecturer
will give you the address"), the account's validity date, short sign-in instructions (including the password change at
first sign-in when the profile enforces it) and the sentence "this sheet is single-use — change your password after
signing in". An account whose password could not be decrypted (lost key ring) gets a sheet saying the password is
unavailable and asking the student to request a reset from the lecturer.

Language (`lang`): `pl`, `en` or `plen` (Polish at the top, English below). Without the parameter — the default language
of the course profile. The PDF is created in the server's memory; it is not written to disk or cached.

A single account (created by hand or after a password reset): the password dialog has a **Pobierz kartkę PDF**
(Download PDF sheet) button that sends the password the browser is showing (`POST /api/v1/accounts/password-sheet`
with `{accountId, password, lang}`, permission `accounts.resetPassword`; a lecturer only for accounts in their courses).
The portal stores nothing; the audit entry `password-sheet.print` contains the account and the language, without the
password.

## 6. Personal data

The preview keeps the data from the file (first and last name, student number, e-mail) until the import is run or
**rejected** — rejecting deletes it from the database. The audit log stores only the file name and row counts. The run
report protects against formula injection in spreadsheets (`'` prefix for values starting with `= + - @`).
