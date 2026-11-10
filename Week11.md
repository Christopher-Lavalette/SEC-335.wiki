<HTML><HEAD></HEAD><BODY><!--StartFragment --><div><div></div><div><div><div><div><div><div><h1><span>eLECTRA Web Application Security Assessment</span></h1><h2><span>1. Initial Reconnaissance</span></h2><h3><span>Nikto Scan</span></h3><p><span>Nikto was used to scan the eLECTRA web application at </span><code><span>192.168.77.80</span></code><span> to identify potential security weaknesses, exposed resources, server configuration issues, and missing security headers.</span></p><p><span>The scan completed with 8,112 requests, zero errors, and 20 reported findings.</span></p><pre><code><span>- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          192.168.77.80
+ Target Hostname:    192.168.77.80
+ Target Port:        80
+ Platform:           Linux/Unix
+ Start Time:         2026-11-09 20:37:18 (GMT-5)
---------------------------------------------------------------------------
+ Server: Apache/2.4.67 (Debian)
+ [000029] /: Cookie electra_session created without the httponly flag.
+ [999997] /robots.txt: Entry '/install-notes.txt' is returned a non-forbidden or redirect HTTP code (200).
+ [750500] /uploads/: Directory indexing found. See: CWE-548
+ [999997] /robots.txt: Entry '/uploads/' is returned a non-forbidden or redirect HTTP code (200).
+ [999996] /robots.txt: contains 3 entries which should be manually viewed.
+ No CGI Directories found.
+ [999990] OPTIONS: Allowed HTTP Methods: GET, HEAD.
+ [600050] Apache/2.4.67 appears to be outdated (current is at least 2.4.68).
+ [999979] /images: RFC-1918 IP address found in the 'location' header. The IP is "10.0.2.100".
+ [999988] /images: The web server may reveal its internal or real IP in the Location header.
+ [013587] /: Suggested security header missing: content-security-policy.
+ [013587] /: Suggested security header missing: permissions-policy.
+ [013587] /: Suggested security header missing: referrer-policy.
+ [013587] /: Suggested security header missing: strict-transport-security.
+ [013587] /: Suggested security header missing: x-content-type-options.
+ [000301] /web.config: ASP config file is accessible.
+ [750500] /css/: Directory indexing found. See: CWE-548
+ [001631] /css/: This might be interesting.
+ [750500] /images/: Directory indexing found. See: CWE-548
+ [007342] /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive.
+ [007352] /: The X-Content-Type-Options header is not set.
+ 8112 requests: 0 errors and 20 items reported on the remote host
+ End Time:           2026-11-09 20:51:28 (GMT-5) (850 seconds)</span></code></pre><h3><span>Key Findings</span></h3><p><span>The scan identified several security concerns:</span></p><ul><li><p><strong><span>Directory indexing:</span></strong><span> The </span><code><span>/uploads/</span></code><span>, </span><code><span>/css/</span></code><span>, and </span><code><span>/images/</span></code><span> directories allow visitors to view their contents.</span></p></li><li><p><strong><span>Sensitive information exposure:</span></strong><span> </span><code><span>/install-notes.txt</span></code><span> is publicly accessible and contains internal application information.</span></p></li><li><p><strong><span>Session cookie security:</span></strong><span> The </span><code><span>electra_session</span></code><span> cookie is created without the </span><code><span>HttpOnly</span></code><span> flag.</span></p></li><li><p><strong><span>Internal IP disclosure:</span></strong><span> The </span><code><span>/images</span></code><span> response reveals the private IP address </span><code><span>10.0.2.100</span></code><span> in its Location header.</span></p></li><li><p><strong><span>Missing security headers:</span></strong><span> The application lacks several recommended headers, including Content-Security-Policy, Permissions-Policy, Referrer-Policy, Strict-Transport-Security, and X-Content-Type-Options.</span></p></li><li><p><strong><span>Exposed configuration:</span></strong><span> The </span><code><span>/web.config</span></code><span> file is accessible.</span></p></li><li><p><strong><span>Server version:</span></strong><span> The server identifies itself as Apache/2.4.67 on Debian.</span></p></li></ul><p><span>These findings indicate weaknesses in the application's information disclosure controls, server configuration, and browser-side security protections.</span></p><h3><span>Burp Suite Interception</span></h3><p><span>The following screenshot shows Burp Suite intercepting an HTTP request to the eLECTRA lab application at </span><code><span>http://192.168.77.80</span></code><span>. Burp Suite was used to inspect application requests and identify parameters that could be tested during later exercises.</span></p><p><span>&lt;img width="1663" height="867" alt="image" src="[</span><a href="https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55](https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55)"><span>https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55](https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55)</span></a><span>" /&gt;</span></p><div><hr></div><h2><span>2. Application Endpoint Mapping</span></h2><p><span>The application's accessible endpoints were mapped by navigating through the customer and administrator interfaces and inspecting their requests.</span></p>
Endpoint | Method | Access | Location in Application | Interesting Inputs
-- | -- | -- | -- | --
/login | GET | Anyone | Customer login | Email address, password
/regiester | GET | Anyone | New connection / Register | Name, email, connection ID, address, password, confirm password
/lookup | GET | Anyone | Bill lookup | Connection ID
/quick/check | GET | Anyone | Quick check | Connection ID
/admin/login | GET | Anyone | Staff login | Email address, password
/admin/login | POST | Anyone | Staff login submission | Email address, password
/home | GET | Customer | Customer dashboard | None
/home/pay | GET | Customer | Dashboard / Pay Now | None
/home/pdf | POST | Customer | Dashboard / Download | Form data
/home/profile | GET | Customer | My Account | Full name, email, billing address, new password
/home/upload | GET | Customer | Upload Documents | Document upload, photo upload
/admin | GET | Administrator | Admin dashboard | Customer ID, meter readings, month, year, new rate
/admin/customers | GET | Administrator | Customers | Name, email, address
/admin/tools | GET | Administrator | Diagnostics | IP address
/admin/tools/ping | GET | Administrator | Diagnostics / Ping | IP address
/admin/logout | POST | Administrator | Staff logout | None
/password/reset | GET | Anyone | Login / Forgot Password | Email address
/password/email | POST | Anyone | Password reset submission | Email address

<h3><span>Recommended Security Improvements</span></h3><ol start="1"><li><p><strong><span>Secure database queries:</span></strong><span> Use prepared statements and parameterized queries throughout the application.</span></p></li><li><p><strong><span>Improve authentication:</span></strong><span> Enforce secure password handling, proper session management, and server-side authorization checks.</span></p></li><li><p><strong><span>Protect sensitive files:</span></strong><span> Remove installation notes, configuration files, and other internal resources from publicly accessible directories.</span></p></li><li><p><strong><span>Prevent XSS:</span></strong><span> Apply context-aware output encoding and validate user input.</span></p></li><li><p><strong><span>Secure file uploads:</span></strong><span> Use strict allow-lists, verify actual file contents, and generate safe filenames.</span></p></li><li><p><strong><span>Disable script execution in uploads:</span></strong><span> Store user-uploaded content outside the web root or configure the directory so uploaded files cannot execute.</span></p></li><li><p><strong><span>Restrict Apache configuration overrides:</span></strong><span> Disable </span><code><span>AllowOverride</span></code><span> for upload directories and prevent users from uploading server configuration files.</span></p></li><li><p><strong><span>Improve HTTP security:</span></strong><span> Configure appropriate security headers and secure session cookies.</span></p></li><li><p><strong><span>Limit database privileges:</span></strong><span> Ensure application database accounts have only the permissions required for their functions.</span></p></li><li><p><strong><span>Improve error handling:</span></strong><span> Prevent internal database and application errors from being displayed to ordinary users.</span></p></li></ol><h3><span>Conclusion</span></h3><p><span>The eLECTRA assessment demonstrated how multiple weaknesses can expose an application to serious security risks. Publicly accessible installation notes revealed internal information, SQL injection allowed authentication bypass and database enumeration, and inadequate upload validation allowed files with alternative extensions and uploaded configuration files to affect server behavior.</span></p><p><span>The most significant findings involved the application's lack of separation between user-controlled input and trusted application functionality. Database queries accepted manipulated input, and uploaded files were stored in a location where Apache could interpret them as executable content.</span></p><p><span>These findings demonstrate the importance of secure input handling, proper access controls, strict file validation, and server configurations that treat uploaded content as untrusted data.</span></p></div></div></div></div></div></div></div><div></div><!--EndFragment --></BODY></HTML>