# SEC-335 — Online Admission System: Web Application Penetration Test

**Target:** `http://192.168.77.90`
**Application:** Online Admission System (OAS)

> Attribution: This lab application is a modified version of a project originally published by [projectworlds.com](https://projectworlds.com/free-projects/php-projects/). The code was intentionally altered to introduce the vulnerabilities documented below for coursework purposes.

---

## Stage One — Reconnaissance

Initial recon was performed with Nikto to fingerprint the server and surface low-hanging issues before manual testing began.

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
| `robots.txt` disclosure | Lists `/studentdoc/`, `/studentpic/`, `/studentproof/`, and `/install-notes.txt` — intended to be hidden, but their existence is advertised in `robots.txt` |
| Directory indexing enabled | `/studentdoc/`, `/studentpic/`, `/studentproof/`, `/css/`, `/mail/`, `/images/` all list their full contents |
| Leftover install file | `/install-notes.txt` contains live credentials (see below) |

<img width="1058" height="520" alt="robots.txt listing" src="https://github.com/user-attachments/assets/ada2a638-e94d-43b5-89e4-6d7a408351f7" />

*`robots.txt` referencing `/install-notes.txt`, `/studentdoc/`, `/studentpic/`, and `/studentproof/`.*

<img width="1080" height="780" alt="install-notes.txt credentials" src="https://github.com/user-attachments/assets/1b6a832e-48c6-4335-9273-08654f67ad5e" />

*`install-notes.txt`, a leftover deployment file exposing admin and database credentials:*
- *Admission manager: `AD00000001` / `admin`*
- *Assistant manager: `AD00002` / `QCoxFrwx`*
- *Database: MySQL on localhost — user `root`, password *(none)*, schema `oas`*

<img width="1043" height="853" alt="studentdoc directory listing" src="https://github.com/user-attachments/assets/3078e2ec-ee7f-42eb-8a83-ad6823e0c5d5" />

*`/studentdoc/` — open directory exposing `4th_Sem_TT_CSE.pdf`, `CSE_Batch_SYLLABUS.pdf`, `Module-2.pdf`, `Module-3.pdf`, and `cse_4thyear.pdf`.*

<img width="1618" height="965" alt="studentpic directory listing" src="https://github.com/user-attachments/assets/e0c1919a-5515-4b2f-9080-c18fa973a65a" />

*`/studentpic/` — open directory exposing four student photographs.*

<img width="1758" height="1030" alt="studentproof directory listing" src="https://github.com/user-attachments/assets/92cb6534-0781-41f7-834b-b52e05cf93d2" />

*`/studentproof/` — open directory exposing `4th_Sem_TT_CSE.pdf`, `Module-3.pdf`, `signature.png`, `Thank-you-blue-banner.png`, `boolean_algebra.pdf`, and a "Thank You" banner image.*

A test account was then registered through the public sign-up form to study the application's ID scheme:

<img width="1758" height="1030" alt="sign-up confirmation" src="https://github.com/user-attachments/assets/f25302bf-4dc2-4b73-aac3-8f3ea23e6721" />

*Confirmation page showing the issued credentials `CUTM00016` / `RVtI6yj5`. The `CUTM#####` format increments sequentially — meaning every account below `CUTM00016` is a predictable, guessable ID. This observation is the basis for Finding 4.*

<img width="1090" height="1086" alt="admission form" src="https://github.com/user-attachments/assets/7a65e6dd-a167-49ba-b88b-bef376f238d7" />

*`/admsnform.php`, reached after logging in with the newly created account.*

> Note: form validation is purely client-side — e.g., entering `12` as a phone number triggers a JS popup warning, but the form still submits the invalid data to the server.

<img width="1518" height="1059" alt="documents.php" src="https://github.com/user-attachments/assets/8d8262ce-1a31-4af0-9575-e210be18be01" />

*`documents.php`, reached after submitting the admission form.*

<img width="1031" height="577" alt=".dockerignore message" src="https://github.com/user-attachments/assets/544903d8-8f0f-44e3-b62e-d760d51239c5" />

*A note left inside `.dockerignore` referencing lab environment hygiene (keeping student VPN config out of the container).*

<img width="1031" height="577" alt="admin.php" src="https://github.com/user-attachments/assets/8f36c824-f1fb-434f-8b65-ff8799e64784" />

*`admin.php`, flagged by Nikto as a possible admin entry point.*

<img width="1286" height="958" alt="adminlogin.php" src="https://github.com/user-attachments/assets/4b3ed150-c7ca-4cb0-bef1-df65696710ba" />

*`/adminlogin.php` — the admin login portal. Input fields appear to be sanitized here. Both leaked credential pairs from `install-notes.txt` (`AD00000001`/`admin` and `AD00002`/`QCoxFrwx`) authenticate successfully.*

<img width="1522" height="889" alt="admin dashboard" src="https://github.com/user-attachments/assets/eedf70f5-ac3d-4b0c-93f2-34bc1ddc84c7" />

*Authenticated admin dashboard — supports viewing applications, entering OMR/marks, creating new manager accounts, and running network diagnostics by IP.*

---

## Stage Two — Vulnerability Exploitation

### Finding 1 — OS Command Injection (Admin Diagnostic Tool)

**Entry point:** `/tools.php` — "diagnostic" / ping utility, reachable even **without** admin authentication.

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

**Impact:** Full remote code execution as the web server user (`www-data`). An attacker can read/write files the web server can access, pivot to the database (root/no password, per recon), or use the box as a foothold into the rest of the network — and because `/tools.php` requires no authentication, this is exploitable by anyone who can reach the host.

---

### Finding 2 — Reflected Cross-Site Scripting (XSS)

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

**Impact:** Combined with the missing `HttpOnly` flag on `PHPSESSID` (also flagged by Nikto), this is a direct path to session hijacking: an attacker who gets a victim to click a crafted link can steal their session cookie and impersonate them, including admin sessions if an admin follows the link.

---

### Finding 3 — Unauthenticated Admin Account Creation (Broken Access Control / Missing Authorization)

**Entry point:** Admin "create manager account" POST request.

**Discovery:** Using the recovered `AD00000001`/`admin` credentials, a test manager account (`test5`) was created through the normal admin UI while intercepting traffic in Burp Suite. Replaying the captured request **without** the session cookie revealed the server does not re-check authorization server-side.

**Steps performed:**
1. Logged in as `AD00000001` / `admin` (from `install-notes.txt`).
2. With Burp Suite intercept **on** (proxying Firefox), submitted the "create account" form for a test account named `test5` / `test5@oas-lab.test`.
3. Sent the captured POST request to **Repeater** and turned intercept off.
4. Confirmed `test5` was created successfully, then **logged out** of the admin session entirely.
5. In Repeater, **deleted the session cookie header** from the request and modified the body parameters: