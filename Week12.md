# SEC-335 - Online Admission System: Web Application Penetration Test

**Target:** `http://192.168.77.90`

**Application:** Online Admission System (OAS)

**Name:** Christopher Lavalette

**Class:** SEC-335

**Date:** 11/15/2026


> Stage One: Reconnaissance can be considered as multiple vulnerabilities as well. Student information and login credentials for accounts should NOT be accessible through skimming webpages, the `install-notes.txt` page should have been deleted and should not be publicly accessible as well as the other discoveries shown below.


***


## Stage One: Reconnaissance

Initial recon was performed with `Nikto` to fingerprint the server and surface low-hanging issues before manual testing began.

```Bash
champuser㉿WIN-ECJNAPU3F11)-[~]
└─$ nikto -host 192.168.77.90                                                                                                
- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          192.168.77.90
+ Target Hostname:    192.168.77.90
+ Target Port:        80
+ Platform:           Linux/Unix
+ Start Time:         2026-11-15 17:24:07 (GMT-5)
---------------------------------------------------------------------------
+ Server: Apache/2.4.67 (Debian)
+ [000029] /: Cookie PHPSESSID created without the httponly flag. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
+ [750500] /studentdoc/: Directory indexing found. See: CWE-548
+ [999997] /robots.txt: Entry '/studentdoc/' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ [999997] /robots.txt: Entry '/install-notes.txt' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ [750500] /studentpic/: Directory indexing found. See: CWE-548
+ [999997] /robots.txt: Entry '/studentpic/' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ [750500] /studentproof/: Directory indexing found. See: CWE-548
+ [999997] /robots.txt: Entry '/studentproof/' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ [999996] /robots.txt: contains 4 entries which should be manually viewed. See: https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt
+ No CGI Directories found (use '-C all' to force check all possible dirs). CGI tests skipped.
+ [999967] /: Web Server returns a valid response with junk HTTP methods which may cause false positives.
+ [600050] Apache/2.4.67 appears to be outdated (current is at least 2.4.68).
+ [999979] /images: RFC-1918 IP address found in the 'location' header. The IP is "10.0.2.100". See: https://portswigger.net/kb/issues/00600300_private-ip-addresses-disclosed
+ [999988] /images: The web server may reveal its internal or real IP in the Location header via a request to with HTTP/1.0. The value is "10.0.2.100". See: https://nvd.nist.gov/vuln/detail/CVE-2000-0649
+ [013587] /: Suggested security header missing: referrer-policy.
+ [013587] /: Suggested security header missing: permissions-policy.
+ [013587] /: Suggested security header missing: strict-transport-security.
+ [013587] /: Suggested security header missing: content-security-policy.
+ [013587] /: Suggested security header missing: x-content-type-options.
+ [001082] /admin.php?en_log_id=0&action=config: EasyNews version 4.3 allows remote admin access. See: https://nvd.nist.gov/vuln/detail/CVE-2006-5412
+ [001083] /admin.php?en_log_id=0&action=users: EasyNews version 4.3 allows remote admin access. See: https://nvd.nist.gov/vuln/detail/CVE-2006-5412
+ [001548] /admin.php: This might be interesting.
+ [750500] /css/: Directory indexing found. See: CWE-548
+ [001631] /css/: This might be interesting.
+ [750500] /mail/: Directory indexing found. See: CWE-548
+ [001742] /mail/: This might be interesting.
+ [750500] /images/: Directory indexing found. See: CWE-548
+ [007224] /.gitignore: .gitignore file found. It is possible to grasp the directory structure.
+ [007279] /.dockerignore: .dockerignore file found. It may be possible to grasp the directory structure and learn more about the site.
+ [007342] /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive.
+ [007352] /: The X-Content-Type-Options header is not set.
+ 8066 requests: 0 errors and 30 items reported on the remote host
+ End Time:           2026-11-15 17:31:17 (GMT-5) (430 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested
```

**Key findings from recon that enabled later exploitation:**

| Discovery | Detail |
|---|---|
| `robots.txt` disclosure | Lists `/studentdoc/`, `/studentpic/`, `/studentproof/`, and `/install-notes.txt`: intended to be hidden, but their existence is advertised in `robots.txt` |
| Directory indexing enabled | `/studentdoc/`, `/studentpic/`, `/studentproof/`, `/css/`, `/mail/`, `/images/` all list their full contents |
| Leftover install file | `/install-notes.txt` contains live credentials (see below) |

<img width="1058" height="520" alt="robots.txt listing" src="https://github.com/user-attachments/assets/ada2a638-e94d-43b5-89e4-6d7a408351f7" />

*`robots.txt` referencing `/install-notes.txt`, `/studentdoc/`, `/studentpic/`, and `/studentproof/`.*

<img width="1080" height="780" alt="install-notes.txt credentials" src="https://github.com/user-attachments/assets/1b6a832e-48c6-4335-9273-08654f67ad5e" />

*`install-notes.txt`, a leftover deployment file exposing admin and database credentials:*
- *Admission manager: `AD00000001` / `admin`*
- *Assistant manager: `AD00002` / `QCoxFrwx`*
- *Database: MySQL on localhost: user `root`, password *(none)*, schema `oas`*

<img width="1043" height="853" alt="studentdoc directory listing" src="https://github.com/user-attachments/assets/3078e2ec-ee7f-42eb-8a83-ad6823e0c5d5" />

*`/studentdoc/`: open directory exposing `4th_Sem_TT_CSE.pdf`, `CSE_Batch_SYLLABUS.pdf`, `Module-2.pdf`, `Module-3.pdf`, and `cse_4thyear.pdf`.*

<img width="1618" height="965" alt="studentpic directory listing" src="https://github.com/user-attachments/assets/e0c1919a-5515-4b2f-9080-c18fa973a65a" />

*`/studentpic/`: open directory exposing four student photographs.*

<img width="1758" height="1030" alt="studentproof directory listing" src="https://github.com/user-attachments/assets/92cb6534-0781-41f7-834b-b52e05cf93d2" />

*`/studentproof/`: open directory exposing `4th_Sem_TT_CSE.pdf`, `Module-3.pdf`, `signature.png`, `Thank-you-blue-banner.png`, `boolean_algebra.pdf`, and a "Thank You" banner image.*

A test account was then registered through the public sign-up form to study the application's ID scheme:

<img width="1228" height="962" alt="image" src="https://github.com/user-attachments/assets/877c3e78-2da3-4fd9-ad71-f5e0860d936b" />

<img width="1758" height="1030" alt="sign-up confirmation" src="https://github.com/user-attachments/assets/f25302bf-4dc2-4b73-aac3-8f3ea23e6721" />

*Confirmation page showing the issued credentials `CUTM00016` / `RVtI6yj5`. The `CUTM#####` format increments sequentially: meaning every account below `CUTM00016` is a predictable, guessable ID. This observation is the basis for Finding 4.*

<img width="1090" height="1086" alt="admission form" src="https://github.com/user-attachments/assets/7a65e6dd-a167-49ba-b88b-bef376f238d7" />

*`/admsnform.php`, reached after logging in with the newly created account.*

> Note: form validation is purely cosmetic: e.g., entering `12` as a phone number triggers a JS popup warning, but the form still submits the invalid data to the server and is accepted.

<img width="1518" height="1059" alt="documents.php" src="https://github.com/user-attachments/assets/8d8262ce-1a31-4af0-9575-e210be18be01" />

*`documents.php`, reached after submitting the admission form.*

<img width="1031" height="577" alt=".dockerignore message" src="https://github.com/user-attachments/assets/544903d8-8f0f-44e3-b62e-d760d51239c5" />

*A note left inside `.dockerignore` referencing lab environment hygiene (keeping student VPN config out of the container).*

<img width="1031" height="577" alt="admin.php" src="https://github.com/user-attachments/assets/8f36c824-f1fb-434f-8b65-ff8799e64784" />

*`admin.php`, flagged by Nikto as a possible admin entry point.*

<img width="1286" height="958" alt="adminlogin.php" src="https://github.com/user-attachments/assets/4b3ed150-c7ca-4cb0-bef1-df65696710ba" />

*`/adminlogin.php`: the admin login portal. Input fields appear to be sanitized here. Both leaked credential pairs from `install-notes.txt` (`AD00000001`/`admin` and `AD00002`/`QCoxFrwx`) authenticate successfully.*

<img width="1522" height="889" alt="admin dashboard" src="https://github.com/user-attachments/assets/eedf70f5-ac3d-4b0c-93f2-34bc1ddc84c7" />

*Authenticated admin dashboard: supports viewing applications, entering OMR/marks, creating new manager accounts, and running network diagnostics by IP.*

***

## Stage Two: Vulnerability Exploitation

### Finding 1: OS Command Injection (Admin Diagnostic Tool)

**Entry point:** `/tools.php`: "diagnostic" / ping utility, reachable even **without** admin authentication.

**Discovery:** The leaked `install-notes.txt` credentials granted admin access, surfacing a built-in network diagnostic tool that pings an arbitrary attacker-supplied IP address. Unauthenticated access to the same page was also confirmed by browsing directly to `/tools.php`.

**Payload / request:** The IP input is passed directly to a shell `ping` call with no sanitization. Appending a semicolon chains an arbitrary second command:

```
192.168.77.90; id
```

**Response / effect:** The page returns the normal ping output *plus* the output of the injected `id` command, confirming the command executed in the context of the web server process:

```
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

<img width="1502" height="842" alt="OS command injection via diagnostic tool" src="https://github.com/user-attachments/assets/fd061413-e1fa-47df-b079-f3af024f2bb9" />

*The `id` command injected via the IP field returns `www-data`, confirming arbitrary OS command execution.*

**Root cause:** User-controlled input is concatenated into a shell command (likely `shell_exec()`/`exec()` wrapping `ping`) with no input validation, no allow-listing of IP format, and no escaping of shell metacharacters.

**Impact:** Full remote code execution as the web server user (`www-data`). An attacker can read/write files the web server can access, pivot to the database (root/no password, per recon), or use the box as a foothold into the rest of the network: and because `/tools.php` requires no authentication, this is exploitable by anyone who can reach the host.

***

### Finding 2: Reflected Cross-Site Scripting (XSS)

**Entry point:** "Track Application" input field on the public landing page.

**Discovery:** The track-application field echoes user input back into the page without encoding. Testing standard XSS probe strings confirmed script execution.

**Payload / request:**

```html
<script>alert(document.cookie)</script>
```

**Response / effect:** The payload executes in the victim's browser, popping an alert box containing the live `PHPSESSID` session cookie value.

<img width="1376" height="1021" alt="Reflected XSS showing session cookie" src="https://github.com/user-attachments/assets/e9f2351d-34aa-4960-aa4a-a9ade1dec2e1" />

*`<script>alert(document.cookie)</script>` entered into the track-application field executes and discloses the `PHPSESSID` cookie.*

**Root cause:** The application reflects the "Track Application" input directly into the HTML response without output encoding/escaping and without any Content-Security-Policy to mitigate inline script execution (confirmed missing by Nikto in Stage One).

**Impact:** Combined with the missing `HttpOnly` flag on `PHPSESSID` (also flagged by Nikto), this is a direct path to session hijacking. An example of possible impacts would be if an attacker gets a victim to click a crafted link. This can be used to steal their session cookie and impersonate them, including admin sessions if an admin follows the link.

***

### Finding 3: Unauthenticated Admin Account Creation (Broken Access Control / Missing Authorization)

**Entry point:** Admin "create manager account" POST request.

**Discovery:** Using the recovered `AD00000001`/`admin` credentials, a test manager account (`test5`) was created through the normal admin UI while intercepting traffic in Burp Suite. Replaying the captured request **without** the session cookie revealed the server does not re-check authorization server-side.

**Steps performed:**
1. Logged in as `AD00000001` / `admin` (from `install-notes.txt`).
2. With Burp Suite intercept **on** (proxying Firefox), submitted the "create account" form for a test account named `test5` / `test5@oas-lab.test`.
3. Sent the captured POST request to **Repeater** and turned intercept off.
4. Confirmed `test5` was created successfully, then **logged out** of the admin session entirely.
5. In Repeater, **deleted the session cookie header** from the request and modified the body parameters:

```
txtname=SEC-335
txteml=unsecure5%40madewithout.acookie
txtid=SEC-335
txtpwd=123
```

6. Clicked **Send**: the account was created with no valid session attached to the request at all.

**Response / effect:** The server returned a success response and created a new fully-privileged manager account - `SEC-335` / password `123` - despite the request carrying no authentication cookie.

<img width="1545" height="1023" alt="Account creation intercepted in Burp Suite" src="https://github.com/user-attachments/assets/20ba03d0-22f1-4bb5-99d9-bb123e579b35" />

*Legitimate admin-authenticated account creation, intercepted in Burp Suite before being sent to Repeater.*

<img width="1642" height="648" alt="Burp Suite intercept enabled" src="https://github.com/user-attachments/assets/c5824cd1-e139-43a1-8c18-cde9c1ebcd76" />

*Burp Suite intercept toggled on, proxying all Firefox traffic.*

<img width="1283" height="793" alt="create button triggering POST" src="https://github.com/user-attachments/assets/6615202d-b122-439f-9553-5c1c8a74bfcf" />

*The "Create" action captured as a POST request, sent to Repeater.*

<img width="1616" height="989" alt="test5 account created" src="https://github.com/user-attachments/assets/df5b1d65-c024-4537-b83b-a57f673c2815" />

*Confirmation that the `test5` account was created successfully via the legitimate, authenticated flow.*

<img width="1409" height="810" alt="Repeater request with cookie removed" src="https://github.com/user-attachments/assets/842bef7d-69ad-47fd-8f8a-1edde12bade0" />

*The same request in Repeater with the session cookie deleted and the body parameters changed to `txtname=SEC-335`, `txteml=unsecure5%40madewithout.acookie`, `txtid=SEC-335`, `txtpwd=123`.*

<img width="1421" height="893" alt="Logging into new unauthorized admin account" src="https://github.com/user-attachments/assets/911f1035-972f-47d6-bbd2-1dfe6afd9759" />

*Successful login as `SEC-335` / `123` - the admin account created with no authenticated session.*

<img width="1574" height="1114" alt="SEC-335 account visible in manager list" src="https://github.com/user-attachments/assets/1d653a1a-1bf2-4b4e-8431-a6c1ec93c8a9" />

*The new `SEC-335` manager account visible in the admin account list, alongside the legitimately created `test5` account.*

**Root cause:** The server-side handler for the "create manager" endpoint performs no session/role check. Authorization is enforced only by the UI hiding the form from unauthenticated users, not by the backend that processes the request.

**Impact:** Complete authentication bypass for privilege escalation. Anyone who knows (or discovers, e.g., via a proxy history, a shared link, or source inspection) the raw POST parameters for this endpoint can mint an arbitrary number of fully privileged admin accounts with no credentials and no session at all.

> *Note: an extra account, `AD00009`, was created by accident during testing when `txtid=` was left blank in an earlier attempt. Only the `SEC-335` account above was created intentionally.*

***

### Finding 4: Insecure Direct Object Reference (IDOR) via Predictable Sequential IDs

**Entry point:** Login `u_id` POST parameter.

**Discovery:** Stage One's sign-up test produced account ID `CUTM00016`, revealing that user IDs are assigned sequentially in the format `CUTM#####`. This means any ID numbered lower than one's own is very likely a valid, pre-existing account.

**Steps performed:**
1. Logged in normally with `CUTM00016` / `RVtI6yj5`, with Burp Suite intercept **on**.
2. Intercepted the login POST request before it reached the server.
3. Changed only the `u_id` parameter from `CUTM00016` to `CUTM00010`: **the password field was left untouched.**
4. Forwarded the request and turned intercept off.

**Response / effect:** The server authenticated the request and returned the full application record for `CUTM00010`, a different student's data, without ever validating that the submitted password belonged to that account.

<img width="1800" height="1108" alt="Login form before tampering" src="https://github.com/user-attachments/assets/950151c9-cad2-458b-9da9-01dd2f7af1f6" />

*Logging in with the legitimately owned `CUTM00016` account, Burp Suite intercept enabled.*
* `Note` This can be done without knowing a password as well, the legitimate account password entered is NOT required and any valid input will lead to same results!


<img width="1336" height="1022" alt="u_id parameter changed in Burp Suite" src="https://github.com/user-attachments/assets/1076ce40-70ee-48c4-bc10-655192d01583" />

*Intercepted login request with `u_id` changed from `CUTM00016` to `CUTM00010`. The password parameter is unchanged.*

<img width="1608" height="1113" alt="Unauthorized access to another student's application" src="https://github.com/user-attachments/assets/240eb350-21a8-4841-9e4e-fd9681182aa2" />

*The server returns `CUTM00010`'s full application record personal and academic data belonging to a different student, accessed with someone else's password.*

**Root cause:** Two compounding flaws: (1) the login handler trusts the client-supplied `u_id` parameter to select which record to authenticate against and display, rather than deriving identity solely from a validated credential pair on the server side; and (2) account IDs are assigned sequentially and are therefore trivially enumerable.

**Impact:** Any authenticated user can view any other applicant's personal data, a textbook IDOR, and because IDs are sequential, an attacker can script enumeration across the entire ID space to harvest every applicant's record without needing to guess or know a single password.

***

## Summary

| # | Vulnerability |   Class   | Entry Point | Auth Required? |
|---|---|---|---|---|
| 1 | OS Command Injection | CWE-78 | `/tools.php` diagnostic/ping tool | No |
| 2 | Reflected XSS |  CWE-79  | "Track Application" input | No |
| 3 | Broken Access Control: unauthenticated privileged account creation | CWE-862 | Admin "create manager" POST endpoint | No (session not validated server-side) |
| 4 | IDOR via predictable sequential IDs | CWE-639 | Login `u_id` parameter | No (u_id schema needs to be understood) |
