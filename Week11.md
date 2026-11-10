# eLECTRA Web Application Penetration Test

**Lab:** eLECTRA Online Electricity Billing Portal (isolated classroom LAN)
**Target:** `192.168.77.80`
**Scope:** Authorized lab exercise — classroom LAN only, no external targets
**Tools used:** Burp Suite (Community), Nikto, sqlmap, Firefox DevTools, nano

This repository documents a full-chain web application assessment of the eLECTRA billing portal, a deliberately vulnerable Laravel-style application built to teach the core methodology behind real-world web app pentesting: map first, probe every input, and let the application's own errors and inconsistencies point you toward the next weakness. Rather than jumping straight to known exploits, this assessment followed the standard loop — **map → authenticate → probe → tamper → upload → review → chain** — treating each vulnerability class as a stepping stone toward the next rather than an isolated finding.

The chain covered here moves from passive reconnaissance, to authentication bypass via SQL injection, to full remote code execution through two independent file upload flaws. Each section below explains not just *what* was done, but *why* it worked — the specific coding or configuration mistake that opened the door.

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
- [Key Takeaways](#key-takeaways)

---

## Summary of Findings

The table below gives a quick-glance view of everything uncovered during this assessment, roughly ordered by how they were chained together rather than strict severity. Several of these findings compound one another — for instance, the leaked admin credentials in Finding #1 made it trivial to reach the staff-only Diagnostics tooling that several later findings depend on.

| # | Finding | Severity | Technique |
|---|---------|----------|-----------|
| 1 | Information disclosure via `robots.txt` / `install-notes.txt` | High | Recon — leaked staff & DB credentials |
| 2 | Missing security headers, outdated Apache, directory indexing | Medium | Nikto scan |
| 3 | Reflected Cross-Site Scripting on bill lookup parameter | High | Unescaped output, quote-free payload |
| 4 | SQL Injection — authentication bypass (customer & staff login) | Critical | `' OR '1'='1'#` |
| 5 | SQL Injection — verbose extraction of `users` / `admins` tables | Critical | sqlmap, `UNION`-based |
| 6 | Unrestricted file upload → Remote Code Execution | Critical | `.htaccess` handler hijack + disguised `.txt` webshell |
| 7 | Upload filter bypass via alternate executable extension | Critical | `.phtml` webshell |

Taken together, these findings represent a complete compromise path: an unauthenticated attacker can go from zero knowledge of the application to remote code execution as the web server user, without ever needing a valid password at any stage.

---

## 1. Reconnaissance

Every engagement should start the same way: quietly gathering information before touching anything that could be logged, blocked, or alerted on. Before any manual probing began, an automated **Nikto** scan was run against the target to get a fast baseline read on the server's configuration, outdated software, and any low-hanging misconfigurations that might save time later. Nikto isn't a silver bullet — it's noisy and generates a lot of false positives — but it's an efficient way to surface the "boring" infrastructure issues that often open doors for more interesting attacks.

The scan flagged several items worth following up on: **directory indexing enabled** on `/uploads/`, `/css/`, and `/images/` (meaning the server will happily list the contents of a folder if no index file is present — a goldmine for finding files that were never meant to be public), a **session cookie missing the `HttpOnly` flag** (which, as explored later in this assessment, is exactly what makes stored XSS escalate into full session hijacking), an **outdated Apache version**, and a complete absence of modern security headers like `Content-Security-Policy` and `Strict-Transport-Security`. None of these are exploitable on their own, but each one removes a layer of defense that would otherwise have made later attacks harder or impossible.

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

With the automated sweep complete, **Burp Suite** was configured as an intercepting proxy sitting between the browser and the target. This is the single most important tool for the rest of the assessment: it lets every request be paused, inspected, and modified before it ever reaches the server — which becomes essential later when spoofing headers that the browser itself won't let you touch directly.

<img width="1663" height="867" alt="Burp Suite intercepting a request to the lab target" src="https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55" />

*Burp Suite intercepting the HTTP request to the lab target at `http://192.168.77.80`.*

---

## 2. Application Mapping

Before attacking anything, it's worth spending real time simply using the application as intended — clicking through every page, every form, and every role available (anonymous visitor, authenticated customer, and eventually staff) to understand the full attack surface. The goal here isn't to find bugs yet; it's to build a map of **every** input the application accepts, because authorization and validation bugs tend to live exactly at the boundaries between roles and pages. A parameter that's safely validated on one page is sometimes handled completely differently on another.

The table below is the result of that mapping exercise — every endpoint discovered, which role can reach it, where it lives in the UI, and which parameters are worth probing first.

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

Already a few things stand out just from mapping alone: `/home/upload` accepts **two separate upload forms** on the same page (a general document upload and a profile photo upload), which — as explored in later sections — turned out to be filtered completely differently from one another, giving two independent paths to the same outcome. Similarly, the staff-only `/admin/tools` Diagnostics page accepting a raw IP address as input is the kind of thing worth circling back to once staff access is obtained.

**Known credentials gathered during recon (see [§3](#3-information-disclosure)):**

| Role | Email | Password |
|---|---|---|
| Billing Operations Manager | `a.deshmukh@electra.lab` | `admin123` |
| Support Supervisor | `v.malone@electra.lab` | `trustno1` |

> Both admin accounts authenticate through the standard `/admin/login` form. One behavior worth noting: once signed into an admin account, the staff login button no longer functions, and there appears to be no working logout path — a session-handling bug worth flagging separately from the main findings, since it suggests session state isn't being properly invalidated or re-checked between role transitions.

---

## 3. Information Disclosure

Nobody starts an assessment at the login form — the smarter move is to see what the application is willing to tell you for free before you've authenticated to anything. Leftover files, deployment notes, and misconfigured `robots.txt` entries are extremely common in real environments, and they're often the fastest route to credentials that nobody remembered to rotate after deployment.

The first and most valuable find here was `/install-notes.txt` — a deployment note that was clearly meant to be deleted before the application went live, but never was. It directly exposed working credentials for two staff-level accounts: the billing operations manager and the support supervisor. Deployment notes like this are a classic real-world finding; entire incident response engagements have started from exactly this kind of leftover file.

<img width="1623" height="904" alt="install-notes.txt showing staff and database credentials" src="https://github.com/user-attachments/assets/2221105d-7c49-437f-823b-654eb1f9c07c" />

*`/install-notes.txt` containing credentials for the billing operations manager, support supervisor, and database.*

Interestingly, the same file also referenced a set of database credentials. Since both exposed admin accounts were still using their original, never-rotated passwords, it's a reasonable working assumption that the database account documented in the same file follows the same pattern and hasn't been changed either — a lead worth testing later once direct database access becomes relevant.

The `robots.txt` file was arguably even more useful than the deployment note itself. Its entire purpose is to tell well-behaved search engine crawlers which paths *not* to index — but to an attacker, a `Disallow` list reads as a curated map of exactly which directories the site owner considers sensitive. Every single entry in this file turned out to be worth following.

<img width="1169" height="484" alt="robots.txt disallow list" src="https://github.com/user-attachments/assets/c3ea3163-c8fb-4e6d-a05c-fa7429a67903" />

*`robots.txt` disallowing crawler access to `/uploads/`, `/backup/`, and `/install-notes.txt`.*

Finally, submitting a known-valid email address to the password reset flow at `/password/reset` → `/password/email` produced an unhandled application error rather than a clean "email sent" message. The resulting `Swift_TransportException (530)` page leaked internal stack trace details about the mail transport layer — a strong signal that the application is running with debug mode enabled in what should be a production-like environment, which has implications for how much other internal detail might leak through error conditions elsewhere in the app.

<img width="1858" height="1114" alt="Swift_TransportException 530 error page" src="https://github.com/user-attachments/assets/783f15f1-81fe-4a05-b31d-bbeabca3a9e1" />

*`Swift_TransportException (530)` returned by `/password/email` after submitting an accepted email address.*

---

## 4. Reflected XSS

Any page that takes user input and echoes it back into the response HTML is a candidate for Cross-Site Scripting, and the Bill Lookup page does exactly that — it prints the submitted connection ID back into the page as part of a "Showing statement history for connection ID: ..." message. The first step in confirming this kind of bug is dropping in a harmless canary string and checking the **raw page source** (not the rendered page) to see whether it comes back escaped (safe) or byte-for-byte (dangerous).

In this case, the `connection` parameter came back completely unescaped. Because this same parameter is also concatenated directly into a SQL query behind the scenes (more on that in the next section), the payload had to deliberately avoid single quotes — a quote character would break the SQL string before the script tag ever got a chance to execute, and the application would simply show a database error instead of firing the alert. Using a quote-free payload sidesteps that entirely and lets the script execute cleanly:

<img width="1691" height="961" alt="Reflected XSS alert popup" src="https://github.com/user-attachments/assets/b01378c2-6d8a-4150-9b2f-7f85a699f2f5" />

*JavaScript `alert("test")` firing via reflected XSS in the `connection` parameter.*

<img width="1609" height="1116" alt="Unescaped input visible in page source" src="https://github.com/user-attachments/assets/81b81d66-2bdb-4322-b301-cd0fbf9e7538" />

*View-source confirming the payload is reflected unescaped into the raw HTML.*

In a real attack scenario, this kind of reflected XSS would typically be weaponized by crafting a malicious link and getting a victim to click it — since the payload only exists in the URL itself and nothing is stored server-side. Combined with the missing `HttpOnly` flag identified during the Nikto scan, a bug like this is one `document.cookie` call away from full session theft.

---

## 5. SQL Injection — Authentication Bypass

This is the finding that unlocked most of what follows. Both the customer and staff login forms build their backend SQL queries by directly concatenating user-submitted input into the query string, rather than using parameterized queries or prepared statements. In practice, that means whatever you type into the Email field doesn't just get *compared against* the database — it becomes part of the SQL command itself.

The classic always-true payload exploits this directly: by closing out the intended string early and appending a condition that's always true, followed by a comment marker to neutralize the rest of the original query (including the password check), the login logic can be tricked into returning a valid user row without ever supplying a correct password.

```sql
' OR '1'='1'#
```

*(Entered into the Email field, with any arbitrary password.)*

What makes this particularly effective is that it worked identically against **both** the customer-facing login and the separate staff login form — meaning both authentication paths share the same fundamental flaw of building raw SQL from untrusted input, just against different backing tables (`users` vs. `admins`).

<img width="1867" height="607" alt="Login bypass logging in as Marcus Holloway" src="https://github.com/user-attachments/assets/f9602707-eb0f-4af4-86a7-ee659997d3b8" />

*Customer login bypass — authenticated as Marcus Holloway with no valid password.*

<img width="1837" height="644" alt="Login bypass logging in as Anita Deshmukh" src="https://github.com/user-attachments/assets/1242dca0-a885-4fc4-ac3b-716dae841a94" />

*Staff login bypass — authenticated as Anita Deshmukh with no valid password.*

Gaining unauthenticated staff access here is a significant pivot point: it opens up the entire admin dashboard, the customer management tooling, and the diagnostics panel referenced earlier in the mapping phase — all without needing a single valid credential.

---

## 6. Unrestricted File Upload → RCE (.htaccess Handler Hijacking)

This is the most impactful finding in the assessment, and it came from chaining together two separate weaknesses rather than exploiting a single obvious bug. The profile photo upload form filters uploaded files purely by **filename** against a blacklist of known-bad extensions — it never inspects the actual file content, and critically, the upload directory itself still honors per-directory Apache configuration overrides. That second detail is what makes this attack possible at all: if `AllowOverride` were disabled for the uploads directory, none of what follows would work.

The attack unfolds in two uploads. First, a malicious `.htaccess` file is uploaded — since `.htaccess` isn't on the filename blacklist, it sails through the filter untouched. This file contains a single directive instructing Apache to treat any `.txt` file in that directory as executable PHP:

<img width="1382" height="852" alt=".htaccess file uploaded successfully" src="https://github.com/user-attachments/assets/023ae999-b874-438b-8646-6b237741ba67" />

*Malicious `.htaccess` (`AddHandler application/x-httpd-php .txt`) uploaded successfully.*

With that handler now redefined for the entire uploads directory, a second file — one that looks entirely innocent, just a plain `.txt` note — is uploaded. In reality it's a one-line PHP webshell disguised with a harmless extension specifically because `.txt` was never considered a threat by the filter:

<img width="1421" height="833" alt="note.txt webshell uploaded successfully" src="https://github.com/user-attachments/assets/bf67bb18-8753-49d3-bc0a-674f1871eac8" />

*`note.txt` — a one-line PHP webshell — uploaded successfully.*

Because the uploaded `.htaccess` has already told Apache to execute `.txt` files as PHP within that directory, requesting `note.txt` directly with a `cmd` query parameter causes the server to run the supplied command and return the output — full remote code execution as the web server user:

<img width="1263" height="441" alt="note.txt executing as PHP, returning id output" src="https://github.com/user-attachments/assets/1c71ce4c-8eab-4b05-a267-d3e842ced396" />

*`/note.txt?cmd=id` executing server-side, returning `uid=33(www-data) gid=33(www-data) groups=33(www-data)`.*

The root cause here isn't really "the `.htaccess` was uploaded" — it's that an executable, user-writable directory was ever allowed to accept per-directory Apache config in the first place. Blacklisting filenames can never fully account for this, because the attacker isn't uploading an executable file at all in the traditional sense; they're redefining what "executable" even means for that directory.

---

## 7. SQL Injection — Automated Extraction with sqlmap

With manual injection already confirmed on the `connection` parameter of `/lookup`, the natural next step was to hand the tedious parts off to **sqlmap** — it's far faster and more thorough at enumerating database structure and dumping data than doing it by hand with `UNION SELECT` payloads one field at a time. That said, sqlmap's output is only useful if you actually read it critically rather than just letting it run; each step below was verified against what the tool reported before moving to the next.

**Step 1 — Detection:**

The first run against the suspected parameter confirms the injection exists, identifies the backend DBMS, and reports which technique sqlmap found most reliable (in this case, a `UNION`-based query, which lines up with the manual extraction methodology).

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch --dbms=mysql
```

<img width="1867" height="1130" alt="sqlmap detecting injection point" src="https://github.com/user-attachments/assets/71b45c10-4418-4d89-8296-d528a770ef5e" />

*sqlmap confirming an injectable parameter on `/lookup`.*

**Step 2 — Database enumeration:**

Once injection is confirmed, the next logical question is simply "what databases exist on this server at all?" — sqlmap queries the DBMS's own system catalog to answer that without needing any prior knowledge of the schema.

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch --dbs
```

<img width="1887" height="1114" alt="sqlmap enumerating databases" src="https://github.com/user-attachments/assets/c30c9805-c039-4246-9de9-565123a19514" />

*Enumerating available databases.*

**Step 3 — Table enumeration:**

Narrowing focus to the `electra` application database, sqlmap pulled back every table name inside it — and the results immediately highlight the two highest-value targets: `users` and `admins`.

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch -D electra --tables
```

<img width="1865" height="1060" alt="sqlmap enumerating tables" src="https://github.com/user-attachments/assets/79ea8733-c414-44e9-8a17-63acbad24b33" />

*Tables discovered inside the `electra` database: `password_resets`, `users`, `admins`, `bills`.*

**Step 4 — Column enumeration:**

Before dumping anything, it's worth confirming exactly which columns exist on the `users` table so the dump can be scoped to just the fields that matter (name, email, password), rather than pulling every column blindly.

```bash
sqlmap -u "http://192.168.77.80/lookup?connection=4100237811" --batch -D electra -T users --columns
```

<img width="1494" height="1113" alt="sqlmap enumerating users table columns" src="https://github.com/user-attachments/assets/33234c36-cd51-4ef9-b3d9-25d562024a88" />

*Columns in the `users` table.*

**Step 5 — Data extraction:**

With the schema fully mapped, the final step dumps the actual credential data from both tables. Notably, sqlmap's built-in hash-cracking dictionary was able to recover at least one plaintext password automatically during the dump — a strong sign that the credential hashing in use (unsalted MD5, as explored in the original write-up) offers essentially no real protection against anyone with a GPU and a wordlist.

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

Between this and the manual authentication bypass in §5, the same underlying flaw was now demonstrated two completely different ways — once as an auth bypass, and once as a full data exfiltration path — which is exactly the kind of redundant confirmation worth including in a real report: it shows the finding isn't a one-off fluke of a specific payload.

---

## 8. Upload Filter Bypass (.phtml)

The *document* upload form (distinct from the profile photo form covered in §6) takes a noticeably more defensive approach — it explicitly checks for and blocks the `.php` extension outright:

<img width="1189" height="439" alt="PHP file upload blocked" src="https://github.com/user-attachments/assets/1461639b-8c6c-4a14-af42-dbc30a0f8a79" />

*`.php` files rejected by the upload filter.*

The problem is that blocking `.php` specifically is a **blacklist** approach, and blacklists are only ever as good as the list itself. Apache, depending on its configuration, is often happy to execute PHP code through several alternate extensions beyond just `.php` — including `.phtml`, `.php5`, and `.pht` — and none of those were accounted for in this filter. Renaming the exact same webshell payload to use the `.phtml` extension instead sailed straight through validation and executed exactly as the blocked `.php` version would have:

<img width="1394" height="654" alt=".phtml webshell executing" src="https://github.com/user-attachments/assets/aca93e32-a5af-4131-ba61-ef966bc64bcf" />

*`.phtml` webshell uploaded and executed, returning `uid=33(www-data) gid=33(www-data) groups=33(www-data)`.*

This finding is a useful companion to §6: where the `.htaccess` chain exploited a filter that only checked filenames against a *short* blacklist, this one exploits the same category of mistake from a slightly different angle — the blacklist simply didn't account for every extension the underlying server is actually willing to execute. Both point to the same underlying fix: validating uploads against an **allow-list** of known-safe types (and ideally verifying actual file content, not just the name) would have closed off every variant of this bug at once, rather than requiring the list to be patched extension-by-extension as new bypasses are discovered.

---

## Key Takeaways

Stepping back from the individual findings, a few broader lessons stand out that would apply just as well to any similar application:

- **Input validation must be server-side and allow-list based.** Both upload bypasses explored here — Content-Type spoofing-adjacent filename tricks and the `.htaccess`/`.phtml` chain — succeeded specifically because the filters relied on blacklists and filename matching rather than verifying actual file content against a known-good set of types. A blacklist is a list of things you've already thought of; an attacker only needs to think of one thing you didn't.
- **Parameterized queries would have closed every SQL injection path in this assessment.** The manual authentication bypass, the verbose `UNION`-based extraction, and the full sqlmap automation all exploited the exact same root cause: raw string concatenation of user input into SQL queries. A single architectural fix — prepared statements — would have eliminated all three findings simultaneously.
- **Output encoding is non-negotiable for reflected content.** The `connection` parameter should be HTML-escaped at render time regardless of what else is true about the request; relying on input validation alone to prevent XSS is fragile, because it only takes one overlooked code path to reintroduce the bug.
- **Secrets don't belong in the web root, ever — not even temporarily.** `install-notes.txt` alone handed over two working admin accounts before a single exploit was run. Deployment artifacts like this should never ship to a production (or production-like) environment in the first place.
- **Uploaded files should never be stored somewhere the web server will execute them**, and directories accepting user uploads should have `AllowOverride None` set so that a malicious `.htaccess` can't redefine server behavior for everyone else sharing that directory.

Taken as a whole, this assessment reinforces a pattern that holds true well beyond this specific lab: individually "minor" issues — a leftover file, a missing header, a blacklist instead of an allow-list — rarely cause damage on their own, but chained together they add up to complete compromise. The real value of a methodology like the one used here isn't finding any single bug; it's refusing to stop at the first one.