# Stage One - Website Recon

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
+ [013587] /: Suggested security header missing: referrer-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy
+ [013587] /: Suggested security header missing: permissions-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy
+ [013587] /: Suggested security header missing: strict-transport-security. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security
+ [013587] /: Suggested security header missing: content-security-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
+ [013587] /: Suggested security header missing: x-content-type-options. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options
+ [001082] /admin.php?en_log_id=0&action=config: EasyNews version 4.3 allows remote admin access. This PHP file should be protected. See: https://nvd.nist.gov/vuln/detail/CVE-2006-5412
+ [001083] /admin.php?en_log_id=0&action=users: EasyNews version 4.3 allows remote admin access. This PHP file should be protected. See: https://nvd.nist.gov/vuln/detail/CVE-2006-5412
+ [001548] /admin.php: This might be interesting.
+ [750500] /css/: Directory indexing found. See: CWE-548
+ [001631] /css/: This might be interesting.
+ [750500] /mail/: Directory indexing found. See: CWE-548
+ [001742] /mail/: This might be interesting.
+ [750500] /images/: Directory indexing found. See: CWE-548
+ [007224] /.gitignore: .gitignore file found. It is possible to grasp the directory structure.
+ [007279] /.dockerignore: .dockerignore file found. It may be possible to grasp the directory structure and learn more about the site.
+ [007342] /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options
+ [007352] /: The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type. See: https://www.netsparker.com/web-vulnerability-scanner/vulnerabilities/missing-content-type-header/
+ 8066 requests: 0 errors and 30 items reported on the remote host
+ End Time:           2026-11-15 17:31:17 (GMT-5) (430 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested




```




<img width="1058" height="520" alt="image" src="https://github.com/user-attachments/assets/ada2a638-e94d-43b5-89e4-6d7a408351f7" />

Screenshot showing the `192.168.77.90/robots.txt` file. Inside the file is a reference to `/install-notes.txt`, `/studnetdoc/`, `/studentpic/`, and `/studentproof/`

<img width="1080" height="780" alt="image" src="https://github.com/user-attachments/assets/1b6a832e-48c6-4335-9273-08654f67ad5e" />

Screenshot showing the `install-notes.txt` file, a left over file containing the login credentials for multiple accounts, including, `Admission manager  : AD00000001 / admin`, `Assistant manager  : AD00002   / QCoxFrwx`, and ` Database: MySQL on localhost - user: root  password: (none) - schema: oas`

<img width="1043" height="853" alt="image" src="https://github.com/user-attachments/assets/3078e2ec-ee7f-42eb-8a83-ad6823e0c5d5" />

Screenshot showing the contents of `/studentdoc/` a directory containing 5 different files: `4th_Sem_TT_CSE.pdf` a file containing time tables for the 2014 - 2015 period. `CSE_Batch_SYLLABUS.pdf` containing class registration and syllabus information. `Module-2.pdf` Web Application Basics - Student Classwork. `Module-3.pdf` JavaScript Pages - Student Classwork . `cse_4thyear.pdf` containing class registration and syllabus information for the 4th years.

<img width="1330" height="794" alt="image" src="https://github.com/user-attachments/assets/e0c1919a-5515-4b2f-9080-c18fa973a65a" />

Screenshot showing the `/studentpic/` directory containing four (4) pictures of the students. 

<img width="1618" height="965" alt="image" src="https://github.com/user-attachments/assets/92cb6534-0781-41f7-834b-b52e05cf93d2" />

Screenshot showing the contents of the `/studentproof/` directory containing 6 files:  a directory containing 5 different files: `4th_Sem_TT_CSE.pdf` a file containing time tables for the 2014 - 2015 period. `Module-3.pdf` JavaScript Pages - Student Classwork . `singature.png` a png image with an image of a singature. `Thank-you-blue-banner.png` an image of a blue banner with white words saying "THANK YOU". `boolean_algebra.pdf` is a pdf file of algebra math homework. `thank-you-blue-ring-banner-horizontal-image-text-over-white-background-41258632.jpg` is an image file showing blue text saying "Thank You" in cursive, with blue circles ranging in various sizes next to the text. 

<img width="1758" height="1030" alt="image" src="https://github.com/user-attachments/assets/f25302bf-4dc2-4b73-aac3-8f3ea23e6721" />

Picture showing the confirmation page accessed when entering accepted information into the sign up page.
Notice the given user ID of `CUTM00016` and password of `RVtI6yj5`. The Account User ID is particularly interesting, as it appears that the format of `CUTM***** ` is used and accounts are created sequentially, meaning there are possibly 15 other accounts with predictable IDs. (Likely less as another account was created in the recon process before the `CUTM00016` account was made.)

<img width="1090" height="1086" alt="image" src="https://github.com/user-attachments/assets/7a65e6dd-a167-49ba-b88b-bef376f238d7" />

Screenshot showing the `/admsnform.php` accessed when logging in with the previously obtained credentials. 

*I noticed when entering in information into the webpages fields, there did not appear to be an actual check for the boxes, it gave me a popup, however the page continued with false information such as phone numbers being listed as 12, which casued a pop-up stating to check the phone number format before accepting it regardless. *

<img width="1518" height="1059" alt="image" src="https://github.com/user-attachments/assets/8d8262ce-1a31-4af0-9575-e210be18be01" />

Screenshot of `documents.php` a webpage accessed from entering in accepted information into `/admsnform.php`. 

<img width="1090" height="591" alt="image" src="https://github.com/user-attachments/assets/544903d8-8f0f-44e3-b62e-d760d51239c5" />

A screenshot showing a third-wall breaking message about keeping student VPN information out of the lab in `/.dockerignore/`

<img width="1031" height="577" alt="image" src="https://github.com/user-attachments/assets/8f36c824-f1fb-434f-8b65-ff8799e64784" />

Screenshot showing the `admin.php` a way to gain entry to admin logins as reported from the Nikto identification. 

<img width="1286" height="958" alt="image" src="https://github.com/user-attachments/assets/4b3ed150-c7ca-4cb0-bef1-df65696710ba" />

Screenshot showing the `/adminlogin.php` webpage where admin login is possible. The inputs appear to be sanitized. 

Both the `Admission manager  : AD00000001 / admin` and `Assistant manager  : AD00002   / QCoxFrwx` account are accesible with the credentials obtained from the `install-notes.txt` webpage'

<img width="1522" height="889" alt="image" src="https://github.com/user-attachments/assets/eedf70f5-ac3d-4b0c-93f2-34bc1ddc84c7" />

Screenshot showing the admin view once logged in. `Admin.php` allows for the view of applications, the entering of OMR, the entering of marks, the ability to create a new manager account, and the ability to perform diagnostics by entering an IP address to test for pings. 

# Stage Two -  Vulnerability Exploitation

## Vulnerability 1 - OS Command Injection 
<img width="1502" height="842" alt="image" src="https://github.com/user-attachments/assets/fd061413-e1fa-47df-b079-f3af024f2bb9" />

This screenshot shows the `diagnostic` tool being used that is accessed through an admin account. With the admin accounts being easily accessible and easily obtainable, this vulnerability is even worse. The website has the ability to ping other hosts for testing purposes. This can be easily exploited by adding a semicolon after the IP address to perform other commands in the OS. In this instance the `id` command was used is seen giving the expected `www-data` output. This shows commands ran in the input run with the same permissions as the server itself. `/tools.php` can also be accessed without admin credentials or login.

## Vulnerability 2 - Reflected XSS / Javascript 
<img width="1376" height="1021" alt="image" src="https://github.com/user-attachments/assets/e9f2351d-34aa-4960-aa4a-a9ade1dec2e1" />
When accessing the website, one of the options on the default landing page is track application. The input field for this is not properly sanitized as visible in the screenshot. The screenshot shows `<script>alert(document.cookie)</script>` being entered and displayed by the website in a popup message showing the PHPSESSID.

## Vulnerability 3 - Unauthenticated Admin Account Creation - Missing Authorization

<img width="1545" height="1023" alt="image" src="https://github.com/user-attachments/assets/20ba03d0-22f1-4bb5-99d9-bb123e579b35" />

To start, an admin account will first be created using the `Admission manager  : AD00000001 / admin` account credentials. This account will be named `test5` with an email of `test5@oas-lab.test`. Burp Suite should be on and intercepting as shown below - Burp Suite in this instance is set as a proxy for Firefox, so all web traffic will go through Burp Suite:

<img width="1642" height="648" alt="image" src="https://github.com/user-attachments/assets/c5824cd1-e139-43a1-8c18-cde9c1ebcd76" />

Intercept is turned `on` inside Burp Suite.

<img width="1283" height="793" alt="image" src="https://github.com/user-attachments/assets/6615202d-b122-439f-9553-5c1c8a74bfcf" />

The create button is then selected to create an account. This will cause a POST request to appear in Burp Suite, the packet will then be right-clicked and sent to repeater. Intercept will then be turned off. 

<img width="1616" height="989" alt="image" src="https://github.com/user-attachments/assets/df5b1d65-c024-4537-b83b-a57f673c2815" />

Inside the website the `test5` account should have been successfully created. The admin account should then be logged out of. 

<img width="1409" height="810" alt="image" src="https://github.com/user-attachments/assets/842bef7d-69ad-47fd-8f8a-1edde12bade0" />

Now that the packet is in Burp Suite's `repeater`, the session cookie can be deleted, and the row making the account in the bottom will be changed to `txtname=SEC-335` instead of test5, and the email `txteml=unsecure5%40madewithout.acookie`. An admin ID will be created with `txtid=SEC-335`, as well as a password will be given by adding it to the `txtpwd=123` part of the POST request. 

Then clicking `send` in repeater will create the `SEC-335` account with the ID of `SEC-335`, an email of `unsecure5@madewithout.acookie` , and with a password of `123`. All of this is done without needing an admin session.

<img width="1421" height="893" alt="image" src="https://github.com/user-attachments/assets/911f1035-972f-47d6-bbd2-1dfe6afd9759" />

The created admin account can then be logged into, USER ID = `SEC-335` & Password = `123`

<img width="1574" height="1114" alt="image" src="https://github.com/user-attachments/assets/1d653a1a-1bf2-4b4e-8431-a6c1ec93c8a9" />

You can then view the newely created manager account as created previously. 

*Note, the AD00009 - SEC-335 account was made accidentally without a `txtid=` being entered, only a single account will be created as entered.*

## Vulnerability 4 - Unauthorized Access to Student Applications through ID manipulation.
This vulnerability will use the vulnerability flaw found with accounts being created sequentially to view previously made accounts. 

<img width="1800" height="1108" alt="image" src="https://github.com/user-attachments/assets/950151c9-cad2-458b-9da9-01dd2f7af1f6" />
Account credentials will be added into their proper inputs. The `CUTM00016` account with the password of `RVtI6yj5` was previously created as part of the recon process. The `Sign Up` option can be selected to create an account, and information relating to do this is viewable in the Recon Stage.

Inside Burp Suite, intercept will be turned on, and `login` should then be clicked on the website.

<img width="1336" height="1022" alt="image" src="https://github.com/user-attachments/assets/1076ce40-70ee-48c4-bc10-655192d01583" />

The u_id tag should then be changed from the actual account ID: `CUTM00016` - Into another account ID. With the accounts being created in sequential order as discovered in the recon phase, meaning, any ID below `CUTM00016` appears to be valid. For this instance, the u_id will be `CUTM00010`. 

The intercepter should be forwarded and then turned off. 

*Importantly, the password did not need to be changed!*

<img width="1608" height="1113" alt="image" src="https://github.com/user-attachments/assets/240eb350-21a8-4841-9e4e-fd9681182aa2" />

The website should then direct you to the altered u_id webpage. The `CUTM00010` qqapplication account as shown in the screenshot above, is visible without any password, this is another extreme vulnerability.   




