# eLECTRA Web Application Penetration Test

**Lab:** eLECTRA Online Electricity Billing Portal (isolated classroom LAN)
**Target:** `192.168.77.80`
**Scope:** Authorized lab exercise — classroom LAN only, no external targets
**Tools used:** Burp Suite (Community), Nikto, sqlmap, Firefox DevTools, nano

This repository documents a full-chain web application assessment of the eLECTRA billing portal, covering reconnaissance, authentication bypass, SQL injection (manual + automated), reflected XSS, and two unrestricted file upload → RCE paths (Content-Type spoofing and blacklist/`.htaccess` bypass).

---

## Table of Contents

- [Summary of Findings](#summary-of-findings)
- [1. Reconnaissance](#1-reconnaissance)
- [2. Application Mapping](#2-application-mapping)
- [3. Information Disclosure](#3-information-disclosure)
- [4. Reflected XSS](#4-reflected-xss)
- [5. SQL Injection — Authentication Bypass](#5-sql-injection--authentication-bypass)
- [6. Unrestricted File Upload → RCE (.htaccess Handler Hijacking)](#6-unrestricted-file-upload--rce-htaccess-handler-hijacking)
- [7. SQL Injection — Automated Extraction with sqlmap](#7-sql-injection--automated-extraction-with-sqlmap)
- [8. Upload Filter Bypass (.phtml)](#8-upload-filter-bypass-phtml)

---

## Summary of Findings

| # | Finding | Severity | Technique |
|---|---------|----------|-----------|
| 1 | Information disclosure via `robots.txt` / `install-notes.txt` | High | Recon — leaked staff & DB credentials |
| 2 | Missing security headers, outdated Apache, directory indexing | Medium | Nikto scan |
| 3 | Reflected Cross-Site Scripting on bill lookup parameter | High | Unescaped output, quote-free payload |
| 4 | SQL Injection — authentication bypass (customer & staff login) | Critical | `' OR '1'='1'#` |
| 5 | SQL Injection — verbose extraction of `users` / `admins` tables | Critical | sqlmap, `UNION`-based |
| 6 | Unrestricted file upload → Remote Code Execution | Critical | `.htaccess` handler hijack + disguised `.txt` webshell |
| 7 | Upload filter bypass via alternate executable extension | Critical | `.phtml` webshell |

---

## 1. Reconnaissance

A Nikto scan against the target surfaced several misconfigurations: missing security headers, an outdated Apache version, directory indexing on `/uploads/`, `/css/`, and `/images/`, a session cookie missing the `HttpOnly` flag, and a `robots.txt` pointing at sensitive paths.

```bash
- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          192.168.77.80
+ Target Hostname:    192.168.77.80
+ Target Port:        80
+ Platform:           Linux/Unix
+ Start Time:         2026-11-09 20:37:18 (GMT-5)
---------------------------------------------------------------------------
+ Server: Apache/2.4.67 (Debian)
+ [000029] /: Cookie electra_session created without the httponly flag. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
+ [999997] /robots.txt: Entry '/install-notes.txt' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ [750500] /uploads/: Directory indexing found. See: CWE-548
+ [999997] /robots.txt: Entry '/uploads/' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ [999996] /robots.txt: contains 3 entries which should be manually viewed. See: https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt
+ No CGI Directories found (use '-C all' to force check all possible dirs). CGI tests skipped.
+ [999990] OPTIONS: Allowed HTTP Methods: GET, HEAD .
+ [600050] Apache/2.4.67 appears to be outdated (current is at least 2.4.68).
+ [999979] /images: RFC-1918 IP address found in the 'location' header. The IP is "10.0.2.100". See: https://portswigger.net/kb/issues/00600300_private-ip-addresses-disclosed
+ [999988] /images: The web server may reveal its internal or real IP in the Location header via a request to with HTTP/1.0. The value is "10.0.2.100". See: https://nvd.nist.gov/vuln/detail/CVE-2000-0649
+ [013587] /: Suggested security header missing: content-security-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
+ [013587] /: Suggested security header missing: permissions-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy
+ [013587] /: Suggested security header missing: referrer-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy
+ [013587] /: Suggested security header missing: strict-transport-security. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security
+ [013587] /: Suggested security header missing: x-content-type-options. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options
+ [000301] /web.config: ASP config file is accessible.
+ [750500] /css/: Directory indexing found. See: CWE-548
+ [001631] /css/: This might be interesting.
+ [750500] /images/: Directory indexing found. See: CWE-548
+ [007342] /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options
+ [007352] /: The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type. See: https://www.netsparker.com/web-vulnerability-scanner/vulnerabilities/missing-content-type-header/
+ 8112 requests: 0 errors and 20 items reported on the remote host
+ End Time:           2026-11-09 20:51:28 (GMT-5) (850 seconds)
```

**Burp Suite** was configured as an intercepting proxy to inspect and tamper with requests to the lab target throughout the assessment.

<img width="1663" height="867" alt="Burp Suite intercepting a request to the lab target" src="https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55" />

*Burp Suite intercepting the HTTP request to the lab target at `http://192.168.77.80`.*

---

## 2. Application Mapping

Clicking through every page and role (anonymous, customer, staff) produced the following endpoint map:

| Endpoint | Method | Who | Where in UI | Interesting Input |
|---|---|---|---|---|
| `/login` | GET | anyone | Login, Customer Login | Email Address, Password |
| `/register` | GET | anyone | New Connection, Register | Name, Email, Connection ID, Address, Password, Confirm Password |
| `/lookup` | GET | anyone | Bill Lookup | Connection ID |
| `/quick/check` | GET | anyone | Quick Check | Connection ID |
| `/admin/login` | GET | anyone | Staff Login | Email Address, Password |
| `/home` | GET | customer | My Dashboard | n/a |
| `/home/pay` | GET | customer | My Dashboard > Pay Now | n/a |
| `/home/pdf` | POST | customer | My Dashboard > Download | n/a |
| `/home/profile` | GET | customer | My Account | Full Name, Email, Billing Address, New Password |
| `/home/upload` | GET | customer | Upload Documents | Document Upload, Photo Upload |
| `/admin` | GET | admin | Admin Dashboard | Add Bill (Customer ID, Readings, Month, Year), Update Rate |
| `/admin/customers` | GET | admin | Customers | Name, Email, Address |
| `/admin/tools`, `/admin/tools/ping` | GET | admin | Diagnostics | IP Address |
| `/admin/login` | POST | anyone | Staff | Email Address, Password |
| `/admin/logout` | POST | admin | Staff Logout | n/a |
| `/password/reset` | GET | anyone | Login > "Forgot your password?" | Email Address |
| `/password/email` | POST | anyone (valid email) | Send Password Reset Link | — |

**Known credentials gathered during recon (see [§3](#3-information-disclosure)):**

| Role | Email | Password |
|---|---|---|
| Billing Operations Manager | `a.deshmukh@electra.lab` | `admin123` |
| Support Supervisor | `v.malone@electra.lab` | `trustno1` |

> Both admin accounts authenticate through the standard `/admin/login` form. One behavior worth noting: once signed into an admin account, the staff login button no longer functions, and there appears to be no working logout path — a session-handling bug worth flagging separately from the main findings.

---

## 3. Information Disclosure

`/install-notes.txt` — a deployment note left in the web root — exposed admin credentials for the billing operations manager and support supervisor accounts, plus database credentials. Since application credentials were unchanged from their defaults, it's reasonable to expect the database account documented in the same file follows the same pattern and is worth testing later.

<img width="1623" height="904" alt="install-notes.txt showing staff and database credentials" src="https://github.com/user-attachments/assets/2221105d-7c49-437f-823b-654eb1f9c07c" />

*`/install-notes.txt` containing credentials for the billing operations manager, support supervisor, and database.*

`robots.txt` disallowed three paths — effectively mapping out the sensitive content for us:

<img width="1169" height="484" alt="robots.txt disallow list" src="https://github.com/user-attachments/assets/c3ea3163-c8fb-4e6d-a05c-fa7429a67903" />

*`robots.txt` disallowing crawler access to `/uploads/`, `/backup/`, and `/install-notes.txt`.*

Submitting a valid (known) email to the password reset flow at `/password/reset` → `/password/email` triggered an unhandled `Swift_TransportException (530)`, leaking stack trace details about the mail transport layer.

<img width="1858" height="1114" alt="Swift_TransportException 530 error page" src="https://github.com/user-attachments/assets/783f15f1-81fe-4a05-b31d-bbeabca3a9e1" />

*`Swift_TransportException (530)` returned by `/password/email` after submitting an accepted email address.*

---

## 4. Reflected XSS

The `connection` parameter on the Bill Lookup page is reflected into the response without output encoding. A quote-free payload (to avoid breaking the underlying SQL string — see [§5](#5-sql-injection--authentication-bypass)) executed successfully:

<img width="1691" height="961" alt="Reflected XSS alert popup" src="https://github.com/user-attachments/assets/b01378c2-6d8a-4150-9b2f-7f85a699f2f5" />

*JavaScript `alert("test")` firing via reflected XSS in the `connection` parameter.*

<img width="1609" height="1116" alt="Unescaped input visible in page source" src="https://github.com/user-attachments/assets/81b81d66-2bdb-4322-b301-cd0fbf9e7538" />

*View-source confirming the payload is reflected unescaped into the raw HTML.*

---

## 5. SQL Injection — Authentication Bypass

The login forms build their queries via unsanitized string concatenation, making the `email` field directly injectable. The classic always-true payload bypassed authentication on both the customer and staff login endpoints:

```sql
' OR '1'='1'#
```

*(Entered into the Email field, with any arbitrary password.)*

<img width="1867" height="607" alt="Login bypass logging in as Marcus Holloway" src="https://github.com/user-attachments/assets/f9602707-eb0f-4af4-86a7-ee659997d3b8" />

*Customer login bypass — authenticated as Marcus Holloway with no valid password.*

<img width="1837" height="644" alt="Login bypass logging in as Anita Deshmukh" src="https://github.com/user-attachments/assets/1242dca0-a885-4fc4-ac3b-716dae841a94" />

*Staff login bypass — authenticated as Anita Deshmukh with no valid password.*

---

## 6. Unrestricted File Upload → RCE (.htaccess Handler Hijacking)

The profile photo upload form filters by filename blacklist only, and the upload directory honors per-directory Apache configuration. This allowed a two-stage bypass: uploading a malicious `.htaccess` to redefine how the server handles `.txt` files, followed by a PHP webshell disguised as a plain text note.

<img width="1382" height="852" alt=".htaccess file uploaded successfully" src="https://github.com/user-attachments/assets/023ae999-b874-438b-8646-6b237741ba67" />

*Malicious `.htaccess` (`AddHandler application/x-httpd-php .txt`) uploaded successfully.*

<img width="1421" height="833" alt="note.txt webshell uploaded successfully" src="https://github.com/user-attachments/assets/bf67bb18-8753-49d3-bc0a-674f1871eac8" />

*`note.txt` — a one-line PHP webshell — uploaded successfully.*

With the handler hijacked, requesting `note.txt` with a `cmd` parameter executed arbitrary OS commands as the web server user:

<img width="1263" height="441" alt="note.txt executing as PHP, returning id output" src="https://github.com/user-attachments/assets/1c71ce4c-8eab-4b05-a267-d3e842ced396" />

*`/note.txt?cmd=id` executing server-side, returning `uid=33(www-data) gid=33(www-data) groups=33(www-data)`.*

---

## 7. SQL Injection — Automated Extraction with sqlmap

With manual injection confirmed on the `connection` parameter of `/lookup`, sqlmap was used to automate detection, database enumeration, and data extraction.

**Step 1 — Detection:**

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch --dbms=mysql
```

<img width="1867" height="1130" alt="sqlmap detecting injection point" src="https://github.com/user-attachments/assets/71b45c10-4418-4d89-8296-d528a770ef5e" />

*sqlmap confirming an injectable parameter on `/lookup`.*

**Step 2 — Database enumeration:**

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch --dbs
```

<img width="1887" height="1114" alt="sqlmap enumerating databases" src="https://github.com/user-attachments/assets/c30c9805-c039-4246-9de9-565123a19514" />

*Enumerating available databases.*

**Step 3 — Table enumeration:**

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch -D electra --tables
```

<img width="1865" height="1060" alt="sqlmap enumerating tables" src="https://github.com/user-attachments/assets/79ea8733-c414-44e9-8a17-63acbad24b33" />

*Tables discovered inside the `electra` database: `password_resets`, `users`, `admins`, `bills`.*

**Step 4 — Column enumeration:**

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch -D electra -T users --columns
```

<img width="1494" height="1113" alt="sqlmap enumerating users table columns" src="https://github.com/user-attachments/assets/33234c36-cd51-4ef9-b3d9-25d562024a88" />

*Columns in the `users` table.*

**Step 5 — Data extraction:**

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch \
   -D electra -T users -C name,email,password --dump
```

<img width="1734" height="1022" alt="sqlmap dumping users table" src="https://github.com/user-attachments/assets/38cd03e9-33cd-4e55-a6c5-eea7a76943a5" />

*Dumped `name`, `email`, and `password` columns from the `users` table.*

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch \
   -D electra -T admins --dump
```

<img width="1921" height="1078" alt="sqlmap dumping admins table" src="https://github.com/user-attachments/assets/29de308a-88f7-4d7c-94c3-195a2d8a22f7" />

*Full dump of the `admins` table.*

---

## 8. Upload Filter Bypass (.phtml)

The document upload form blocks `.php` outright:

<img width="1189" height="439" alt="PHP file upload blocked" src="https://github.com/user-attachments/assets/1461639b-8c6c-4a14-af42-dbc30a0f8a79" />

*`.php` files rejected by the upload filter.*

However, the filter relies on a blacklist rather than an allow-list, and the alternate executable extension `.phtml` was not blocked — and is still executed by the server:

<img width="1394" height="654" alt=".phtml webshell executing" src="https://github.com/user-attachments/assets/aca93e32-a5af-4131-ba61-ef966bc64bcf" />

*`.phtml` webshell uploaded and executed, returning `uid=33(www-data) gid=33(www-data) groups=33(www-data)`.*

---

## Key Takeaways

- **Input validation must be server-side and allow-list based.** Both upload bypasses (Content-Type spoofing and the `.phtml`/`.htaccess` chain) succeeded because filters relied on blacklists and client-controlled metadata.
- **Parameterized queries would have closed every SQLi path** — manual auth bypass, verbose extraction, and sqlmap automation all exploited the same root cause: unsanitized string concatenation into SQL.
- **Output encoding prevents reflected XSS.** The `connection` parameter should be HTML-escaped on render regardless of what reaches it.
- **Secrets don't belong in the web root.** `install-notes.txt` alone provided two working admin accounts before any exploitation occurred.
- **Uploaded files should never be stored in an executable, web-reachable directory**, and directories should disable `.htaccess` overrides (`AllowOverride None`).