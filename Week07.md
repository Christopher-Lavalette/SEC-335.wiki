<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>SEC-335 Linux Privilege Escalation Lab: Vulnerability, Discovery &amp; Exploitation Guide</span></h1><h2><span>Objective</span></h2><p><span>The objective of this lab was to perform a systematic Linux privilege-escalation investigation against a designated target system. The purpose was to identify security weaknesses in the system's configuration, determine whether those weaknesses could allow an unprivileged user to execute commands with elevated privileges, test the identified attack vectors, and document the results using terminal screenshots.</span></p><p><span>Privilege escalation occurs when a user obtains permissions beyond those originally assigned to their account. On Linux systems, one of the most significant forms of privilege escalation is gaining root-level access. The root account has extensive control over the operating system, including the ability to modify system files, manage user accounts, change permissions, and execute administrative commands.</span></p><p><span>The investigation began with an initial SSH session under a standard user account. From there, automated enumeration with LinPEAS was combined with manual inspection of filesystem permissions, SUID binaries, sudo rules, scheduled tasks, executable search paths, and login-time scripts.</span></p><p><span>The lab examined the following potential privilege-escalation vectors:</span></p><ul><li><p><strong><span>LinPEAS enumeration:</span></strong><span> Automated identification of suspicious permissions, binaries, scheduled tasks, and system configurations.</span></p></li><li><p><strong><span>SUID binaries:</span></strong><span> Examination of executables that run with the privileges of their owning user rather than only those of the user who launches them.</span></p></li><li><p><strong><span>Sudo permissions:</span></strong><span> Identification of commands that the initial user could execute with elevated privileges, particularly commands that could invoke other programs.</span></p></li><li><p><strong><span>Writable directories and scripts:</span></strong><span> Inspection of locations where an unprivileged user might modify files subsequently executed by a privileged process.</span></p></li><li><p><strong><span>Root cron jobs:</span></strong><span> Analysis of scheduled tasks that run as root and may execute scripts or binaries with insufficiently restricted permissions.</span></p></li><li><p><strong><span>Missing executables:</span></strong><span> Investigation of scheduled tasks that reference executable files that are absent from their expected locations.</span></p></li><li><p><strong><span>PATH configuration:</span></strong><span> Assessment of whether privileged processes could resolve executable names to untrusted programs.</span></p></li><li><p><strong><span>Message of the Day (MOTD) scripts:</span></strong><span> Examination of login-time scripts for unsafe permissions and unauthorized modification opportunities.</span></p></li><li><p><strong><span>SUID Python:</span></strong><span> Evaluation of an interpreter configured with the SUID permission bit and assessment of whether it could be used to obtain elevated execution.</span></p></li></ul><p><span>The overall goal was not simply to find suspicious configurations, but to determine how each configuration could affect the security of the system. Each test was documented using screenshots and terminal output so that the findings could be reviewed and reproduced within the authorized lab environment.</span></p><h2><span>Lab Environment</span></h2>
Item | Value
-- | --
Target hostname | ws-01
Target IP | 192.168.3.205
SSH port | 10001
Initial user | bthomas
Initial UID | 1004
Enumeration tool | LinPEAS

<p><span>The target was accessed through SSH using the nonstandard port </span><code><span>10001</span></code><span>. The initial account, </span><code><span>bthomas</span></code><span>, had a user ID of </span><code><span>1004</span></code><span>, indicating that the investigation began from a standard user context rather than an existing root shell.</span></p><p><span>This starting point was important because the purpose of privilege-escalation testing is to determine whether an account with limited permissions can exploit a system configuration weakness to obtain greater access.</span></p><p><span>The hostname, user identity, and available sudo permissions were checked at the beginning of the investigation. These initial checks established a baseline against which subsequent privilege changes could be compared.</span></p><p><span>The lab was divided into separate phases, with each phase focusing on a particular class of vulnerability. This approach helped organize the investigation and made it easier to connect each screenshot to the configuration being examined and the outcome of the corresponding test.</span></p><h1><span>Phase 0: Preparation and Enumeration</span></h1><h2><span>Initial Access and Sudo Permissions</span></h2><p><span>&lt;img width="1347" height="565" alt="image" src="</span><a href="https://github.com/user-attachments/assets/0dc7e721-f1f1-4bfc-abf5-7ea4391ecbc9"><span>https://github.com/user-attachments/assets/0dc7e721-f1f1-4bfc-abf5-7ea4391ecbc9</span></a><span>" /&gt;</span></p><p><span>This screenshot documents the initial connection to the target system and the first round of identity and permission checks. The hostname identifies the machine under investigation, while the user identity confirms the account associated with the current shell.</span></p><p><span>The </span><code><span>id</span></code><span> command is particularly useful during privilege-escalation testing because it displays the user's UID, primary group, and supplementary group memberships. These values help establish the permissions available to the account and provide a reference point for determining whether a later test changes the effective security context.</span></p><p><span>The hostname command confirms that subsequent commands are being executed on the intended target rather than on the attacker's local system or another remote host.</span></p><p><span>The </span><code><span>sudo -l</span></code><span> command lists the commands the current user is permitted to execute through sudo. Depending on the system configuration, a rule may allow a specific command to run as root, require a password, or permit execution without a password through the </span><code><span>NOPASSWD</span></code><span> option.</span></p><p><span>Sudo permissions deserve careful attention because the security implications depend on more than the command's name. Some permitted programs support options, interpreters, file operations, or subprocess execution that can extend their behavior beyond the intended administrative task.</span></p><p><span>For this reason, the sudo output was treated as an important source of information during the initial enumeration stage. Any unusually broad permission or command with the ability to execute additional programs warranted further investigation.</span></p><p><span>The screenshot also establishes the initial user context for the remainder of the lab. This baseline is essential when determining whether a later test produced a real privilege escalation or merely executed a command without changing the user's effective permissions.</span></p><h2><span>LinPEAS Full Output</span></h2><p><a href="https://github.com/Christopher-Lavalette/SEC-335/blob/main/LinPEAS-ng_Output_Lavalette.txt"><span>View the full LinPEAS output</span></a></p><p><span>&lt;img width="1185" height="872" alt="image" src="</span><a href="https://github.com/user-attachments/assets/8969f83c-4d3c-4617-a1ee-6e83176b2b36"><span>https://github.com/user-attachments/assets/8969f83c-4d3c-4617-a1ee-6e83176b2b36</span></a><span>" /&gt;</span></p><p><span>LinPEAS was used to automate much of the initial reconnaissance. LinPEAS is a Linux privilege-escalation enumeration script designed to identify configuration weaknesses and system characteristics that may be relevant to an escalation attempt.</span></p><p><span>Automated enumeration is useful because a Linux system can contain hundreds of files, executables, services, and configuration settings that may affect privilege boundaries. Reviewing every item manually would be time-consuming and could make it easier to overlook an important configuration.</span></p><p><span>LinPEAS consolidates information from multiple parts of the system, helping an investigator prioritize potentially interesting findings. Depending on the system and the checks supported by the version in use, this can include:</span></p><ul><li><p><span>Operating system and kernel information.</span></p></li><li><p><span>Current user identity and group memberships.</span></p></li><li><p><span>Sudo configuration and permitted commands.</span></p></li><li><p><span>SUID and SGID executables.</span></p></li><li><p><span>Writable files and directories.</span></p></li><li><p><span>Cron jobs and other scheduled tasks.</span></p></li><li><p><span>Environment variables and PATH configuration.</span></p></li><li><p><span>Installed interpreters and administrative utilities.</span></p></li><li><p><span>Suspicious file permissions and potentially exposed configuration files.</span></p></li></ul><p><span>The LinPEAS output was retained as a separate report so that the full enumeration results could be reviewed without relying exclusively on the screenshots included in this document.</span></p><p><span>The screenshot provides a visual record of the automated enumeration process and its output. It should be interpreted as the discovery stage of the investigation rather than proof that any particular vulnerability was exploitable.</span></p><p><span>A critical distinction in security testing is that automated tools identify potential attack surfaces, not necessarily confirmed vulnerabilities. For example, a SUID executable may be legitimate, a writable directory may not be used by any privileged process, and a scheduled task may be safely configured despite appearing interesting in an enumeration report.</span></p><p><span>The findings generated by LinPEAS were therefore followed by manual checks to determine file ownership, permissions, script contents, execution context, and the relationship between each suspicious configuration and a privileged process.</span></p><p><span>Combining automated discovery with manual verification provided a more reliable basis for evaluating the target's security posture.</span></p><h2><span>Manual Enumeration</span></h2><p><span>&lt;img width="1281" height="885" alt="image" src="</span><a href="https://github.com/user-attachments/assets/20b24f32-6a28-45bc-bd7d-a8ea6dfdb8af"><span>https://github.com/user-attachments/assets/20b24f32-6a28-45bc-bd7d-a8ea6dfdb8af</span></a><span>" /&gt;</span></p><p><span>After the automated enumeration stage, additional commands were used to inspect the filesystem and system configuration directly.</span></p><p><span>The first command searched for SUID executables:</span></p><pre><code><span>find / -perm -4000 -type f 2&gt;/dev/null</span></code></pre><p><span>The </span><code><span>/</span></code><span> argument instructs </span><code><span>find</span></code><span> to begin searching at the filesystem root. The </span><code><span>-perm -4000</span></code><span> condition identifies regular files with the SUID permission bit set, while </span><code><span>-type f</span></code><span> limits the results to regular files. The redirection </span><code><span>2&gt;/dev/null</span></code><span> suppresses error messages, such as permission-denied notifications, that could otherwise clutter the output.</span></p><p><span>SUID permissions can be legitimate, particularly for system utilities that need to perform narrowly scoped privileged operations. However, an unexpected SUID interpreter or a custom executable with unsafe behavior can present a significant security risk.</span></p><p><span>The following commands were used to inspect directories that appeared relevant to the lab:</span></p><pre><code><span>ls -ld /opt/lab/bin
ls -la /opt/lab/bin
ls -ld /opt/lab/scripts
ls -la /opt/lab/scripts
ls -ld /etc/update-motd.d
cat /etc/cron.d/lab-backup
cat /etc/cron.d/lab-rotate
cat /etc/cron.d/lab-agent
echo "$PATH"</span></code></pre><p><span>These commands served several purposes.</span></p><p><span>The </span><code><span>ls -ld</span></code><span> commands display the permissions and ownership of the directories themselves. This is important because directory permissions determine whether a user can create, delete, or rename entries within a directory.</span></p><p><span>The </span><code><span>ls -la</span></code><span> commands display directory contents, including hidden entries, file ownership, permission bits, and filenames. Examining both a directory and its contents helps distinguish between a writable directory containing protected files and a protected directory containing writable files.</span></p><p><span>The </span><code><span>cat</span></code><span> commands display the contents of the lab's cron configuration files. These files identify scheduled tasks and provide information about the commands or scripts executed by those tasks.</span></p><p><span>Finally, </span><code><span>echo "$PATH"</span></code><span> displays the executable search path for the current shell. This variable is important because a command executed by name may be resolved using the directories listed in PATH, in their configured order.</span></p><p><span>&lt;img width="1184" height="610" alt="image" src="</span><a href="https://github.com/user-attachments/assets/2e65567b-4d52-4668-9e7c-fd249dc77527"><span>https://github.com/user-attachments/assets/2e65567b-4d52-4668-9e7c-fd249dc77527</span></a><span>" /&gt;</span></p><p><span>Additional checks focused on executable permissions, the contents of scripts, and the tools available within the lab environment:</span></p><pre><code><span>cat /etc/profile.d/lab-path.sh
ls -l /opt/lab/bin/agent
ls -l /opt/lab/bin/python3
cat /opt/lab/bin/backup.sh
cat /opt/lab/scripts/rotate.sh
ls -la /opt/lab/tools</span></code></pre><p><span>The PATH configuration file was inspected to understand how the lab environment configured executable lookup. The agent and Python paths were examined to determine whether the expected files existed and what permissions were assigned to them.</span></p><p><span>The backup and rotation scripts were reviewed to identify the operations they performed and determine whether their contents or locations could be modified by an unprivileged user.</span></p><p><span>The </span><code><span>/opt/lab/tools</span></code><span> directory was also examined because its contents were relevant to the sudo rule investigated in Phase 2.</span></p><p><span>This manual enumeration stage connected the findings from LinPEAS to specific system components. It provided the context needed to evaluate whether a potential weakness involved a privileged execution path, an unsafe permission assignment, or an executable that could be replaced or influenced by the initial user.</span></p><h1><span>Phase 1: Writable Directory and Root Cron Job</span></h1><h2><span>Discovery</span></h2><p><span>&lt;img width="926" height="380" alt="image" src="</span><a href="https://github.com/user-attachments/assets/5e40714a-f135-48d0-af8c-3f10b56939a9"><span>https://github.com/user-attachments/assets/5e40714a-f135-48d0-af8c-3f10b56939a9</span></a><span>" /&gt;</span></p><p><span>The first privilege-escalation investigation focused on the backup script and the scheduled task responsible for executing it.</span></p><p><span>The following commands were used to inspect the relevant configuration and files:</span></p><pre><code><span>cat /etc/cron.d/lab-backup
ls -ld /opt/lab/bin
cat /opt/lab/bin/backup.sh</span></code></pre><p><span>The cron configuration identified the scheduled backup task, while the directory listing and script contents provided information about the files involved in its execution.</span></p><p><span>Cron is a Linux scheduling mechanism that runs commands automatically at configured intervals. A cron entry in </span><code><span>/etc/cron.d/</span></code><span> generally specifies the execution schedule, the account under which the task should run, and the command to execute.</span></p><p><span>A scheduled task running as root can perform administrative operations without requiring a root user to initiate each execution manually. This is useful for legitimate system maintenance, but it can create a privilege-escalation vulnerability if an unprivileged user can modify a script that the privileged task subsequently executes.</span></p><p><span>The important security relationship is between the identity of the user who controls a file and the privileges of the process that executes it. If a script is writable by an ordinary user but is executed by a root-owned scheduled task, the script's contents may effectively determine which commands run with root privileges.</span></p><p><span>The directory permissions are also relevant. Write access to a parent directory may allow a user to replace or rename entries even when the permissions on an existing file appear restrictive. Both the directory and the script must therefore be evaluated when assessing the security of a scheduled task.</span></p><p><span>The discovery stage established the configuration being tested. The subsequent modification and verification stages were used to assess whether that configuration could result in privileged execution.</span></p><h2><span>Script Modification</span></h2><p><span>The following script was used during the test:</span></p><pre><code><span>cat &gt; /opt/lab/bin/backup.sh &lt;&lt;'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootshell
chmod u+s /tmp/rootshell
echo "[V1] Backup cron payload executed"
EOF
chmod +x /opt/lab/bin/backup.sh
cat /opt/lab/bin/backup.sh</span></code></pre><p><span>The script was designed to perform three operations.</span></p><p><span>First, it attempted to copy the system Bash executable to </span><code><span>/tmp/rootshell</span></code><span>. Second, it attempted to apply the SUID permission bit to the copied executable. Third, it printed a marker message to indicate that the test script had run.</span></p><p><span>The marker was intended to help distinguish execution of the test payload from ordinary output produced by the system. The copied executable was intended to provide a means of checking whether the scheduled task had created a file with elevated execution privileges.</span></p><p><span>The </span><code><span>#!/bin/bash</span></code><span> line identifies the interpreter that should execute the script. The </span><code><span>chmod +x</span></code><span> command adds executable permission to the script, and the final </span><code><span>cat</span></code><span> command displays the file contents for inspection.</span></p><p><span>The following shorter commands were also entered:</span></p><pre><code><span>echo '#!/bin/bash' &gt; /opt/lab/bin/backup.sh
echo 'cp /bin/bash /tmp/rootshell; chmod u+s /tmp/rootshell' &gt;&gt; /opt/lab/bin/backup.sh</span></code></pre><p><span>These commands demonstrate an alternative way to write the test script by creating the first line and appending the command sequence.</span></p><p><span>&lt;img width="1649" height="677" alt="image" src="</span><a href="https://github.com/user-attachments/assets/2d3d4d5c-65b2-4f9f-81a4-2832517fc7e7"><span>https://github.com/user-attachments/assets/2d3d4d5c-65b2-4f9f-81a4-2832517fc7e7</span></a><span>" /&gt;</span></p><p><span>The screenshot documents the script modification and provides a record of the test payload that was placed in the backup script.</span></p><p><span>This step illustrates why write permissions on privileged scripts are security-sensitive. If a privileged task executes a script whose contents can be changed by an unprivileged account, the user may be able to influence the commands performed by the privileged process.</span></p><p><span>The test was designed to assess this relationship in the controlled lab environment. The existence of the modified script alone, however, does not establish that the scheduled task executed it successfully or that the resulting file provided root-level access. Those conclusions require evidence from the verification stage.</span></p><h2><span>Verification</span></h2><p><span>&lt;img width="1596" height="828" alt="image" src="</span><a href="https://github.com/user-attachments/assets/8e15f197-a5ca-4d21-9849-7f43dcbe1702"><span>https://github.com/user-attachments/assets/8e15f197-a5ca-4d21-9849-7f43dcbe1702</span></a><span>" /&gt;</span></p><p><span>After allowing time for the scheduled task to run, the resulting shell was tested. The screenshot records the observed result and shows root effective privileges.</span></p><p><span>This verification step was important because cron jobs execute according to their configured schedules rather than necessarily running immediately after a file is modified.</span></p><p><span>The expected sequence was that the scheduled task would execute the backup script, the script would create the copied Bash executable, and the SUID permission would be applied to that executable. If all relevant conditions were satisfied, executing the resulting file in the appropriate manner could demonstrate an effective-UID change.</span></p><p><span>The presence of a root effective UID is stronger evidence than merely observing a script modification. It demonstrates that the tested process was operating with elevated effective privileges at the time of the identity check.</span></p><p><span>The result supports the conclusion that the backup-task configuration allowed a privilege-escalation path under the conditions shown in the screenshot.</span></p><p><span>From a defensive perspective, the backup script should be owned by a trusted administrative account and protected against modification by unprivileged users. Its parent directory should also have restrictive permissions, and the cron configuration should execute only trusted scripts from controlled locations.</span></p><p><span>Temporary directories such as </span><code><span>/tmp</span></code><span> should not be used to store privileged SUID executables. A safer backup design would avoid creating executable copies with elevated permissions and would restrict the scheduled task to the minimum privileges required for its intended function.</span></p><h1><span>Phase 2: Sudo NOPASSWD Wildcard Using find</span></h1><p><span>&lt;img width="1306" height="588" alt="image" src="</span><a href="https://github.com/user-attachments/assets/867eb97b-2bf3-45ac-86fb-ab6dadb38e4b"><span>https://github.com/user-attachments/assets/867eb97b-2bf3-45ac-86fb-ab6dadb38e4b</span></a><span>" /&gt;</span></p><p><span>This phase investigated a sudo rule involving the </span><code><span>find</span></code><span> utility and the lab tools directory.</span></p><p><span>The following command was used to test the configured permission:</span></p><pre><code><span>sudo find /opt/lab/tools/ -exec /bin/bash -p \;</span></code></pre><p><span>The </span><code><span>sudo</span></code><span> command requests execution under the identity authorized by the applicable sudo rule. The </span><code><span>find</span></code><span> utility searches a directory tree, while its </span><code><span>-exec</span></code><span> option allows it to execute another command as part of the search operation.</span></p><p><span>The </span><code><span>/bin/bash -p</span></code><span> portion invokes Bash in privileged mode. When Bash is started in a context where its real and effective identities differ, the </span><code><span>-p</span></code><span> option helps preserve the effective privileges rather than automatically discarding them under the conditions defined by Bash.</span></p><p><span>The security concern in this phase was not simply that the user could execute </span><code><span>find</span></code><span>. The important question was whether the sudo policy permitted a command with additional execution capabilities to run with root privileges and whether the permitted arguments could be used to exceed the intended scope of the rule.</span></p><p><span>A </span><code><span>NOPASSWD</span></code><span> rule removes the password prompt for the specific command or command specification covered by the policy. It does not, by itself, mean that the user has unrestricted sudo access. The actual scope depends on the rule, its argument restrictions, and the behavior of the permitted executable.</span></p><p><span>Wildcard-based sudo rules require particularly careful review because their matching behavior may be broader than administrators intend. Where a permitted utility can execute other programs, even a seemingly narrow command allowance may provide more authority than expected.</span></p><p><span>After the test, the </span><code><span>hostname</span></code><span> and </span><code><span>id</span></code><span> commands were used to check the target system and the resulting identity.</span></p><p><span>The hostname check confirmed which machine was being tested. The identity check was used to determine whether the command resulted in root-level execution rather than merely opening a shell under the original user's permissions.</span></p><p><span>The screenshot serves as the evidence for this phase. The final assessment should be based on the identity information actually displayed, including the effective UID and group memberships, rather than assuming that the presence of a sudo rule automatically proves a successful escalation.</span></p><p><span>The defensive recommendation is to avoid granting elevated execution to utilities that support arbitrary command execution unless the associated risks are fully understood and controlled. Sudo rules should specify the narrowest possible command, arguments, and execution context. Administrators should also test the effective policy and review whether a permitted utility can launch subprocesses or invoke an interpreter.</span></p><h1><span>Phase 3: World-Writable Cron Script</span></h1><h2><span>Script Modification</span></h2><p><span>&lt;img width="1590" height="590" alt="image" src="</span><a href="https://github.com/user-attachments/assets/9bdfc31e-f4fd-4f2f-9091-cbd9398c0aaa"><span>https://github.com/user-attachments/assets/9bdfc31e-f4fd-4f2f-9091-cbd9398c0aaa</span></a><span>" /&gt;</span></p><p><span>This phase examined the log-rotation script located at </span><code><span>/opt/lab/scripts/rotate.sh</span></code><span>.</span></p><p><span>Log rotation is a routine maintenance operation that prevents log files from consuming excessive disk space. A rotation script may rename, compress, archive, or remove old logs and create new files for ongoing logging.</span></p><p><span>When a rotation script is executed by a privileged scheduled task, its ownership and permissions become important security controls. An unprivileged user should not be able to modify a script that a root process executes.</span></p><p><span>The following commands were used to replace the contents of the rotation script during the test:</span></p><pre><code><span>echo '#!/bin/bash' &gt; /opt/lab/scripts/rotate.sh
echo 'cp /bin/bash /tmp/rootshell; chmod u+s /tmp/rootshell' &gt;&gt; /opt/lab/scripts/rotate.sh</span></code></pre><p><span>The first command writes the interpreter declaration to the file, replacing its existing contents. The second command appends the test commands that attempt to create a copied Bash executable and apply the SUID permission bit.</span></p><p><span>The modification was intended to determine whether the scheduled rotation process would execute the altered script with elevated privileges.</span></p><p><span>The central weakness being investigated was the combination of script write access and privileged scheduled execution. If an ordinary user can modify the commands in a script that runs as root, the user may be able to influence the actions of the root process.</span></p><p><span>This is distinct from a script that is merely executable by all users. Execute permission determines whether a file can be run, whereas write permission determines whether its contents can be changed. The relevant security question is whether an untrusted user can change a file that a privileged process trusts.</span></p><p><span>The permissions on the parent directory must also be considered. A file may have restrictive write permissions while its containing directory allows an unprivileged user to replace or rename it.</span></p><h2><span>Verification</span></h2><p><span>&lt;img width="1601" height="779" alt="image" src="</span><a href="https://github.com/user-attachments/assets/74d110b5-e5d7-4267-84f0-b75a2f8d69ce"><span>https://github.com/user-attachments/assets/74d110b5-e5d7-4267-84f0-b75a2f8d69ce</span></a><span>" /&gt;</span></p><p><span>The screenshot documents the observed result after allowing the scheduled task sufficient time to run.</span></p><p><span>The verification stage was intended to establish whether the modified rotation script was executed and whether the resulting process or executable exhibited elevated privileges.</span></p><p><span>The distinction between modifying a script and confirming its execution is important. A successful file write establishes that the contents changed, but it does not establish that a cron task subsequently executed those contents. Likewise, observing a newly created file does not necessarily prove that the file can provide root privileges.</span></p><p><span>The strongest evidence is the identity output from the resulting process, supported by the relevant script and cron configuration. The screenshot should therefore be interpreted according to the specific output it contains.</span></p><p><span>If the effective identity shown is root, the test demonstrates that the configuration provided an escalation path under the conditions observed. If the screenshot only shows the script modification or a file's existence, the finding should instead be documented as a potential vulnerability or an incomplete verification.</span></p><p><span>The appropriate remediation is to make the rotation script writable only by trusted administrators, protect the containing directory, and ensure that the scheduled task references the intended script through a controlled path. Privileged maintenance scripts should also be reviewed for unsafe use of temporary files, environment variables, and executable search paths.</span></p><h1><span>Phase 4: Missing Agent Binary</span></h1><h2><span>Initial Investigation</span></h2><p><span>&lt;img width="1607" height="511" alt="image" src="</span><a href="https://github.com/user-attachments/assets/d6e06841-4324-422e-af68-50bc2de31645"><span>https://github.com/user-attachments/assets/d6e06841-4324-422e-af68-50bc2de31645</span></a><span>" /&gt;</span></p><p><span>The fourth phase investigated a root-scheduled task that referenced </span><code><span>/opt/lab/bin/agent</span></code><span>.</span></p><p><span>During the initial enumeration, the expected agent executable was found to be absent. This observation was significant because the security of a scheduled task depends not only on the command it is configured to run, but also on who controls the executable that the command resolves to.</span></p><p><span>A missing executable does not automatically constitute a privilege-escalation vulnerability. The risk depends on whether an unprivileged user can create the missing file or otherwise influence the path used by the privileged task.</span></p><p><span>For example, if a root cron job references a fixed executable path and the parent directory is writable by an ordinary user, that user may be able to place a replacement executable at the expected location. If the cron job later executes that file as root, the executable's behavior may be determined by the unprivileged user.</span></p><p><span>Conversely, if the directory is protected and only root can create files within it, the absence of the executable may cause the task to fail without creating an escalation path.</span></p><p><span>The investigation therefore focused on the relationship between the scheduled command, the missing binary, the directory permissions, and the task's execution identity.</span></p><h2><span>Post-Wait Verification</span></h2><p><span>&lt;img width="1662" height="650" alt="image" src="</span><a href="https://github.com/user-attachments/assets/ff0de7dd-1c0f-46b0-bb84-2b1f4ed7f612"><span>https://github.com/user-attachments/assets/ff0de7dd-1c0f-46b0-bb84-2b1f4ed7f612</span></a><span>" /&gt;</span></p><p><span>This screenshot documents the observed system state after the scheduled task had time to run.</span></p><p><span>The purpose of the post-wait check was to determine whether the task's execution produced a change that could be associated with the suspected missing-binary configuration.</span></p><p><span>A delayed verification step is appropriate for scheduled tasks because the task may run only at particular intervals. However, the elapsed time alone does not prove that the task executed, and a change in system state must be linked to the relevant task before it can be treated as evidence of successful exploitation.</span></p><p><span>A complete assessment of this vector should distinguish among three possibilities:</span></p><ol start="1"><li><p><span>The scheduled task attempted to run the missing executable and failed.</span></p></li><li><p><span>The executable became available, but the task did not demonstrate elevated execution.</span></p></li><li><p><span>The task executed an executable that an unprivileged user could control, resulting in verified privileged execution.</span></p></li></ol><p><span>The screenshot provides the evidence for the observed outcome. The finding should be classified according to that evidence rather than assuming that an absent executable necessarily results in privilege escalation.</span></p><p><span>To prevent this class of vulnerability, administrators should ensure that privileged scheduled tasks reference trusted executables in protected directories. Missing executables should be treated as configuration errors that require correction, not as files that unprivileged users can create on behalf of a privileged service.</span></p><p><span>File ownership, parent-directory permissions, and the exact command used by the scheduler should all be reviewed when assessing the security of this configuration.</span></p><h1><span>Phase 5: PATH Hijacking</span></h1><p><span>&lt;img width="1252" height="780" alt="image" src="</span><a href="https://github.com/user-attachments/assets/5b7a5fb8-9bf9-434b-902a-f8a92b61a81b"><span>https://github.com/user-attachments/assets/5b7a5fb8-9bf9-434b-902a-f8a92b61a81b</span></a><span>" /&gt;</span></p><p><span>This phase examined the PATH environment variable and its role in locating executable programs.</span></p><p><span>PATH is a colon-separated list of directories that a shell or another program may search when a command is specified by name rather than by an absolute path. The order of these directories matters because a matching executable in an earlier directory may be selected before one in a later directory.</span></p><p><span>The investigation identified a configuration in which </span><code><span>/opt/lab/bin</span></code><span> appeared first in the PATH value being examined.</span></p><p><span>This arrangement can be problematic if a privileged script executes commands by name and an unprivileged user can create or modify executables in the directories searched by that script. Under those conditions, a command intended to invoke a trusted system utility may resolve to an unintended executable.</span></p><p><span>For example, the security risk arises when a privileged process searches an untrusted directory before trusted system locations and relies on PATH to select a program. If the process instead uses a trusted absolute executable path, that particular name-resolution risk is reduced.</span></p><p><span>However, the presence of a directory at the beginning of PATH does not independently prove that an exploitable condition exists. The investigator must determine which process uses the variable, whether the process runs with elevated privileges, whether it inherits the relevant PATH value, and whether an unprivileged user can influence the searched directory or the files within it.</span></p><p><span>The screenshot documents the PATH-related investigation and the test performed for this vector.</span></p><p><span>This phase highlights the importance of environment control in privileged execution. Environment variables can influence program behavior, and scripts that run as root should not rely on untrusted environment settings.</span></p><p><span>Defensive measures include using a known, restricted PATH for privileged scripts, specifying trusted absolute paths for executable commands, protecting all directories used by privileged processes, and avoiding the inheritance of environment values from untrusted users.</span></p><p><span>Administrators should also review how cron, sudo, service managers, and login scripts establish their environments, because different execution mechanisms may provide different environment variables and search paths.</span></p><h1><span>Phase 6: World-Writable MOTD Directory</span></h1><h2><span>Script Preparation</span></h2><p><span>&lt;img width="1524" height="543" alt="image" src="</span><a href="https://github.com/user-attachments/assets/ff69ccbf-babc-47a6-a247-45f326e1f32b"><span>https://github.com/user-attachments/assets/ff69ccbf-babc-47a6-a247-45f326e1f32b</span></a><span>" /&gt;</span></p><p><span>This phase examined the system's Message of the Day (MOTD) configuration.</span></p><p><span>The MOTD is a message displayed to users during login on systems configured to provide one. Linux distributions may generate or assemble this message through scripts located in directories such as </span><code><span>/etc/update-motd.d/</span></code><span>.</span></p><p><span>Depending on the distribution and authentication configuration, these scripts may run during login or as part of the process that prepares the message shown to an incoming user. The privileges under which they execute depend on the specific implementation and how the scripts are invoked.</span></p><p><span>A writable MOTD script can become a security concern if it is executed by a privileged process and an unprivileged user is allowed to modify its contents. In that situation, the script may provide a route to influence actions performed during a later login.</span></p><p><span>The following script was prepared to test execution during a subsequent SSH login:</span></p><pre><code><span>cat &gt; /etc/update-motd.d/99-lab-pwn &lt;&lt;'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootshell
chmod u+s /tmp/rootshell
echo "[V6] MOTD payload executed"
EOF
chmod +x /etc/update-motd.d/99-lab-pwn
cat /etc/update-motd.d/99-lab-pwn</span></code></pre><p><span>The script was designed to create a copied Bash executable, apply the SUID permission bit, and print a distinctive marker message.</span></p><p><span>The marker was particularly useful because it provided a visible indication that the test script had been invoked. Without a recognizable marker, it could be more difficult to distinguish the output of the test from other login messages.</span></p><p><span>The </span><code><span>chmod +x</span></code><span> command added executable permission to the newly created script, while the final </span><code><span>cat</span></code><span> command displayed its contents for confirmation.</span></p><p><span>This preparation step established the file used for the login-time test. However, file creation and executable permissions alone do not establish that the script will run with root privileges. The script's ownership, the permissions of its parent directory, and the login mechanism's execution context are all relevant to the outcome.</span></p><h2><span>Login Verification</span></h2><p><span>&lt;img width="922" height="839" alt="image" src="</span><a href="https://github.com/user-attachments/assets/4d4e6568-e32f-4a3a-877c-6bcbab1b0b30"><span>https://github.com/user-attachments/assets/4d4e6568-e32f-4a3a-877c-6bcbab1b0b30</span></a><span>" /&gt;</span></p><p><span>After preparing the script, the SSH session was disconnected and re-established to test the behavior of the login process.</span></p><p><span>The login output contains the following marker:</span></p><pre><code><span>[V6] MOTD payload executed</span></code></pre><p><span>The marker is evidence that the test script was executed in the context of the observed login sequence. This is more informative than simply confirming that the script exists because it connects the test file to an actual execution event.</span></p><p><span>The result was then examined further to determine whether the script's actions had affected the process's privileges.</span></p><p><span>&lt;img width="971" height="437" alt="image" src="</span><a href="https://github.com/user-attachments/assets/51443d7e-deef-4ea7-b57f-d4eec3ec55dd"><span>https://github.com/user-attachments/assets/51443d7e-deef-4ea7-b57f-d4eec3ec55dd</span></a><span>" /&gt;</span></p><p><span>The verification output shows the hostname and </span><code><span>euid=0(root)</span></code><span>. The real UID remained associated with </span><code><span>bthomas</span></code><span>, while the effective UID was root.</span></p><p><span>The distinction between real and effective user IDs is important when interpreting Linux privilege-escalation results.</span></p><p><span>The real UID identifies the user associated with the process's original identity. The effective UID is used for many permission checks and can determine which resources the process is authorized to access.</span></p><p><span>A process with a real UID belonging to an ordinary user and an effective UID of zero is operating with root effective privileges, even though its original user identity has not changed.</span></p><p><span>The observed identity difference is consistent with a SUID-based privilege transition. In the context of this test, the marker and identity output provide separate pieces of evidence: the marker indicates that the MOTD test script ran, while the effective UID output indicates that the tested process had root effective privileges.</span></p><p><span>Together, these results support the conclusion that the MOTD configuration provided a privilege-escalation path under the conditions observed in the lab.</span></p><p><span>From a defensive perspective, MOTD scripts should be owned and controlled by trusted administrators. Unprivileged users must not be able to create or modify executable scripts in directories processed by privileged login components.</span></p><p><span>Administrators should also verify the actual MOTD implementation used by their distribution, remove unauthorized scripts, and audit login-time execution paths. Because these scripts may run automatically as users connect, unsafe permissions can expose a privileged execution path repeatedly rather than only during a manually initiated administrative operation.</span></p><h1><span>Phase 7: SUID Python</span></h1><p><span>&lt;img width="1452" height="922" alt="image" src="</span><a href="https://github.com/user-attachments/assets/42dd7662-36b2-440d-81f8-ac826d8ebaf7"><span>https://github.com/user-attachments/assets/42dd7662-36b2-440d-81f8-ac826d8ebaf7</span></a><span>" /&gt;</span></p><p><span>The final exploitation phase examined a Python executable identified during enumeration with the SUID permission bit set.</span></p><p><span>Python is an interpreter capable of executing scripts, importing modules, accessing files, and launching subprocesses. A privileged interpreter can therefore have broader implications than a narrowly scoped executable designed to perform one administrative operation.</span></p><p><span>The SUID bit causes an executable to run with the effective identity of its owner under applicable conditions. When a program owned by root is executed with SUID enabled, the process may obtain an effective UID of zero. Operating-system restrictions and executable behavior can affect whether this transition actually occurs.</span></p><p><span>A SUID interpreter is particularly sensitive because an interpreter can execute a wide range of operations rather than being limited to one predefined administrative function.</span></p><p><span>The one-liner shown in the screenshot attempted to change the process identity to root and launch a privileged shell. The purpose of the test was to determine whether the SUID Python executable could preserve or obtain sufficient privileges to run commands as root.</span></p><p><span>The identity and hostname were checked with:</span></p><pre><code><span>hostname
id</span></code></pre><p><span>The hostname check confirmed the machine on which the test was performed. The </span><code><span>id</span></code><span> command provided information about the real and effective user and group identities associated with the resulting process.</span></p><p><span>For a successful transition to a fully root-identified process, the output would generally be expected to show </span><code><span>uid=0(root)</span></code><span> and </span><code><span>gid=0(root)</span></code><span> when both the user and primary group identities had changed. However, successful root execution does not always require both the real and effective IDs to be zero. The actual identity fields must be interpreted in the context of the test being performed.</span></p><p><span>It is also important to distinguish between an executable having the SUID bit set and that executable successfully providing privileged execution. The SUID permission may be ignored in certain execution contexts, and the interpreter or operating system may prevent the intended privilege transition.</span></p><p><span>The screenshot documents the SUID Python test, but the final conclusion must follow the actual output shown in the evidence. If the identity check confirms root privileges, the test demonstrates a successful escalation. If the command fails or the process retains the original effective identity, the result should be documented as an unsuccessful test of a potentially dangerous configuration.</span></p><p><span>The defensive recommendation is to remove unnecessary SUID permissions from interpreters and other general-purpose executables. Where privileged functionality is required, administrators should prefer narrowly scoped tools that perform only the necessary operation and validate their inputs.</span></p><p><span>Regular permission audits should identify unexpected SUID files, verify their ownership and intended purpose, and investigate any executable that does not match the organization's approved system configuration.</span></p><h1><span>Security Findings and Lessons Learned</span></h1><p><span>The lab demonstrated how several different Linux configuration weaknesses can create opportunities for privilege escalation. Although the individual mechanisms differed, the underlying security problem was often similar: a privileged process relied on a file, executable, directory, or environment setting that was not adequately protected from an unprivileged user.</span></p><p><span>The findings should be interpreted according to the evidence collected during each phase. A suspicious permission is an indicator for further investigation, whereas a verified identity change provides direct evidence of an elevated execution context.</span></p><h2><span>1. Writable Directories</span></h2><p><span>Writable directories can create security risks when they contain scripts or executables used by privileged processes.</span></p><p><span>Directory permissions determine whether a user can create, remove, or rename entries within the directory. As a result, an unprivileged user may be able to influence which file a privileged process executes even if the existing executable itself is not directly writable.</span></p><p><span>The investigation of </span><code><span>/opt/lab/bin</span></code><span> and </span><code><span>/opt/lab/scripts</span></code><span> highlighted the importance of checking both directory permissions and the permissions of individual files.</span></p><p><strong><span>Lesson learned:</span></strong><span> Privileged execution paths must be protected at every relevant filesystem level. Administrators should review file ownership, directory ownership, write permissions, and the possibility of file replacement.</span></p><h2><span>2. Cron Jobs</span></h2><p><span>Cron jobs allow commands to run automatically at predetermined intervals. This makes them useful for backups, log rotation, maintenance, and monitoring, but it also means that a vulnerable script can be executed repeatedly without direct intervention by an administrator.</span></p><p><span>A root cron job that executes a script writable by an ordinary user can turn a filesystem permission weakness into a privilege-escalation vulnerability.</span></p><p><span>The backup and rotation investigations demonstrated why scheduled tasks must be evaluated together with the files they execute.</span></p><p><strong><span>Lesson learned:</span></strong><span> Root-scheduled scripts should be writable only by trusted administrators. Their parent directories and all dependencies should also be protected, and their execution paths should not rely on files that unprivileged users can replace.</span></p><h2><span>3. Sudo Rules and Wildcard Permissions</span></h2><p><span>Sudo provides a mechanism for granting controlled administrative access without sharing the root password. Its security depends on defining the permitted commands and arguments carefully.</span></p><p><span>A rule that permits a program with extensive functionality may grant more authority than the administrator intended. This is especially relevant when the permitted program can launch other commands, invoke interpreters, or operate on user-controlled paths.</span></p><p><span>The </span><code><span>find</span></code><span> investigation demonstrated the need to consider a command's full capabilities rather than evaluating only its primary purpose.</span></p><p><strong><span>Lesson learned:</span></strong><span> Sudo rules should follow the principle of least privilege. Administrators should avoid broad wildcard specifications and unrestricted access to utilities that can execute arbitrary commands.</span></p><h2><span>4. Missing Executables</span></h2><p><span>A privileged scheduled task that references a missing executable may indicate an incomplete deployment or a configuration error.</span></p><p><span>The security impact depends on whether an unprivileged user can create or replace the executable at the expected path. If the path is protected, the missing file may simply cause the task to fail. If the path is writable by an unprivileged user, the task may be exposed to executable replacement.</span></p><p><strong><span>Lesson learned:</span></strong><span> Privileged tasks should reference trusted executables in protected directories. Missing dependencies should be corrected by authorized administrators, and scheduled tasks should not depend on executable paths that ordinary users can populate.</span></p><h2><span>5. PATH Configuration</span></h2><p><span>PATH controls how programs locate executables specified by name. When a privileged script inherits an unsafe PATH or searches an untrusted directory before trusted system directories, an unprivileged user may be able to influence which executable runs.</span></p><p><span>The investigation of </span><code><span>/opt/lab/bin</span></code><span> highlighted the importance of understanding the order of directories in the executable search path and the identity of the process using that path.</span></p><p><strong><span>Lesson learned:</span></strong><span> Privileged scripts should use a controlled PATH and trusted absolute executable paths where appropriate. Directories searched by privileged processes must not be writable by untrusted users.</span></p><h2><span>6. MOTD Scripts</span></h2><p><span>MOTD scripts can run as part of the login process and may be invoked automatically when users establish a session.</span></p><p><span>If an unprivileged user can modify a script that is executed by a privileged login component, the resulting execution may occur under an elevated identity.</span></p><p><span>The login marker and effective-UID verification in this phase demonstrated the importance of examining not only scheduled tasks but also scripts triggered by routine authentication events.</span></p><p><strong><span>Lesson learned:</span></strong><span> Login-time scripts must be protected from unauthorized modification. Administrators should audit MOTD configuration, ownership, directory permissions, and the privileges under which login-related scripts execute.</span></p><h2><span>7. SUID Binaries</span></h2><p><span>SUID executables can perform operations using the effective identity of their owner. This behavior is sometimes necessary for legitimate system functions, but unexpected SUID permissions can expose powerful execution paths.</span></p><p><span>General-purpose interpreters deserve special scrutiny because they can perform many different operations and may be capable of launching subprocesses.</span></p><p><span>The SUID Python test emphasized the need to validate the actual runtime identity rather than assuming that the presence of the SUID bit guarantees successful root execution.</span></p><p><strong><span>Lesson learned:</span></strong><span> SUID permissions should be limited to executables that require them. Administrators should remove unnecessary SUID bits, verify ownership, and investigate unusual or custom SUID executables.</span></p><h2><span>8. Evidence-Based Vulnerability Reporting</span></h2><p><span>One of the most important lessons from the lab was the need to separate discovery, testing, and verification.</span></p><p><span>Automated enumeration may identify a suspicious file or permission, but further analysis is required to determine whether it creates a viable attack path. Similarly, a modified script does not establish successful exploitation unless there is evidence that a privileged process executed the modification and produced the expected result.</span></p><p><span>A strong vulnerability report should document:</span></p><ul><li><p><span>The affected file, directory, executable, or configuration.</span></p></li><li><p><span>The permissions and ownership that create the weakness.</span></p></li><li><p><span>The privileged process or service involved.</span></p></li><li><p><span>The test performed in the authorized environment.</span></p></li><li><p><span>The observed output and resulting identity.</span></p></li><li><p><span>The security impact if the weakness is confirmed.</span></p></li><li><p><span>The remediation needed to prevent recurrence.</span></p></li></ul><p><span>This approach makes the findings easier to reproduce, review, and prioritize. It also prevents potential vulnerabilities from being incorrectly reported as confirmed privilege escalations.</span></p><h1><span>Conclusion</span></h1><p><span>This lab combined automated enumeration with manual inspection to investigate multiple Linux privilege-escalation mechanisms on the target system </span><code><span>ws-01</span></code><span>.</span></p><p><span>Beginning with the standard user account </span><code><span>bthomas</span></code><span>, the investigation used LinPEAS to identify potentially interesting system configurations and then examined relevant files, permissions, cron entries, sudo rules, executable paths, and login-time scripts.</span></p><p><span>The subsequent phases investigated a writable backup script executed by a root cron job, a sudo permission involving </span><code><span>find</span></code><span>, a writable rotation script, a scheduled task referencing a missing agent executable, PATH-based executable lookup, MOTD script execution, and a SUID Python interpreter.</span></p><p><span>The tests illustrated how privilege escalation can result from weaknesses in the relationships between user-controlled resources and privileged processes. A script does not need to be a system binary to create a security risk: if a privileged process executes a script that an ordinary user can modify, the script can become an indirect mechanism for influencing privileged operations.</span></p><p><span>Similarly, sudo rules must be evaluated according to the complete capabilities of the permitted program, and SUID permissions must be assessed according to the behavior of the executable and the resulting process identity.</span></p><p><span>The LinPEAS report and terminal screenshots provide the supporting evidence for the investigation. Together, they document the enumeration process, the configurations examined, the tests performed, and the observed outcomes.</span></p><p><span>The final security assessment should distinguish confirmed privilege escalation from potential vulnerabilities that require additional verification. Where the evidence shows an effective UID of zero, that identity change provides a clear indication of elevated execution privileges. Where the evidence shows only a suspicious configuration or a modified file, the finding should be reported at the level supported by the available output.</span></p><p><span>The overall conclusion is that secure Linux administration requires careful control of filesystem permissions, scheduled tasks, sudo policies, executable search paths, login-time scripts, and SUID binaries. Enforcing least privilege, protecting privileged execution paths, and validating system configurations can significantly reduce the risk of an unprivileged user obtaining unauthorized root access.</span></p><p><span>This lab reinforced the value of combining automated tools with manual analysis and evidence-based reporting. Effective privilege-escalation assessment depends not only on identifying weaknesses, but also on understanding their technical implications, verifying their impact, and recommending practical remediation measures.</span></p></body></html><!--EndFragment-->
</body>
</html># SEC-335 Linux Privilege Escalation Lab: Vulnerability, Discovery & Exploitation Guide

## Objective

The objective of this lab was to perform a systematic Linux privilege-escalation investigation against a designated target system. The purpose was to identify security weaknesses in the system's configuration, determine whether those weaknesses could allow an unprivileged user to execute commands with elevated privileges, test the identified attack vectors, and document the results using terminal screenshots.

Privilege escalation occurs when a user obtains permissions beyond those originally assigned to their account. On Linux systems, one of the most significant forms of privilege escalation is gaining root-level access. The root account has extensive control over the operating system, including the ability to modify system files, manage user accounts, change permissions, and execute administrative commands.

The investigation began with an initial SSH session under a standard user account. From there, automated enumeration with LinPEAS was combined with manual inspection of filesystem permissions, SUID binaries, sudo rules, scheduled tasks, executable search paths, and login-time scripts.

The lab examined the following potential privilege-escalation vectors:

- **LinPEAS enumeration:** Automated identification of suspicious permissions, binaries, scheduled tasks, and system configurations.
- **SUID binaries:** Examination of executables that run with the privileges of their owning user rather than only those of the user who launches them.
- **Sudo permissions:** Identification of commands that the initial user could execute with elevated privileges, particularly commands that could invoke other programs.
- **Writable directories and scripts:** Inspection of locations where an unprivileged user might modify files subsequently executed by a privileged process.
- **Root cron jobs:** Analysis of scheduled tasks that run as root and may execute scripts or binaries with insufficiently restricted permissions.
- **Missing executables:** Investigation of scheduled tasks that reference executable files that are absent from their expected locations.
- **PATH configuration:** Assessment of whether privileged processes could resolve executable names to untrusted programs.
- **Message of the Day (MOTD) scripts:** Examination of login-time scripts for unsafe permissions and unauthorized modification opportunities.
- **SUID Python:** Evaluation of an interpreter configured with the SUID permission bit and assessment of whether it could be used to obtain elevated execution.

The overall goal was not simply to find suspicious configurations, but to determine how each configuration could affect the security of the system. Each test was documented using screenshots and terminal output so that the findings could be reviewed and reproduced within the authorized lab environment.

## Lab Environment

| Item | Value |
| --- | --- |
| Target hostname | `ws-01` |
| Target IP | `192.168.3.205` |
| SSH port | `10001` |
| Initial user | `bthomas` |
| Initial UID | `1004` |
| Enumeration tool | LinPEAS |

The target was accessed through SSH using the nonstandard port `10001`. The initial account, `bthomas`, had a user ID of `1004`, indicating that the investigation began from a standard user context rather than an existing root shell.

This starting point was important because the purpose of privilege-escalation testing is to determine whether an account with limited permissions can exploit a system configuration weakness to obtain greater access.

The hostname, user identity, and available sudo permissions were checked at the beginning of the investigation. These initial checks established a baseline against which subsequent privilege changes could be compared.

The lab was divided into separate phases, with each phase focusing on a particular class of vulnerability. This approach helped organize the investigation and made it easier to connect each screenshot to the configuration being examined and the outcome of the corresponding test.

# Phase 0: Preparation and Enumeration

## Initial Access and Sudo Permissions

<img width="1347" height="565" alt="image" src="https://github.com/user-attachments/assets/0dc7e721-f1f1-4bfc-abf5-7ea4391ecbc9" />

This screenshot documents the initial connection to the target system and the first round of identity and permission checks. The hostname identifies the machine under investigation, while the user identity confirms the account associated with the current shell.

The `id` command is particularly useful during privilege-escalation testing because it displays the user's UID, primary group, and supplementary group memberships. These values help establish the permissions available to the account and provide a reference point for determining whether a later test changes the effective security context.

The hostname command confirms that subsequent commands are being executed on the intended target rather than on the attacker's local system or another remote host.

The `sudo -l` command lists the commands the current user is permitted to execute through sudo. Depending on the system configuration, a rule may allow a specific command to run as root, require a password, or permit execution without a password through the `NOPASSWD` option.

Sudo permissions deserve careful attention because the security implications depend on more than the command's name. Some permitted programs support options, interpreters, file operations, or subprocess execution that can extend their behavior beyond the intended administrative task.

For this reason, the sudo output was treated as an important source of information during the initial enumeration stage. Any unusually broad permission or command with the ability to execute additional programs warranted further investigation.

The screenshot also establishes the initial user context for the remainder of the lab. This baseline is essential when determining whether a later test produced a real privilege escalation or merely executed a command without changing the user's effective permissions.

## LinPEAS Full Output

[[View the full LinPEAS output](https://github.com/Christopher-Lavalette/SEC-335/blob/main/LinPEAS-ng_Output_Lavalette.txt)](https://github.com/Christopher-Lavalette/SEC-335/blob/main/LinPEAS-ng_Output_Lavalette.txt)

<img width="1185" height="872" alt="image" src="https://github.com/user-attachments/assets/8969f83c-4d3c-4617-a1ee-6e83176b2b36" />

LinPEAS was used to automate much of the initial reconnaissance. LinPEAS is a Linux privilege-escalation enumeration script designed to identify configuration weaknesses and system characteristics that may be relevant to an escalation attempt.

Automated enumeration is useful because a Linux system can contain hundreds of files, executables, services, and configuration settings that may affect privilege boundaries. Reviewing every item manually would be time-consuming and could make it easier to overlook an important configuration.

LinPEAS consolidates information from multiple parts of the system, helping an investigator prioritize potentially interesting findings. Depending on the system and the checks supported by the version in use, this can include:

- Operating system and kernel information.
- Current user identity and group memberships.
- Sudo configuration and permitted commands.
- SUID and SGID executables.
- Writable files and directories.
- Cron jobs and other scheduled tasks.
- Environment variables and PATH configuration.
- Installed interpreters and administrative utilities.
- Suspicious file permissions and potentially exposed configuration files.

The LinPEAS output was retained as a separate report so that the full enumeration results could be reviewed without relying exclusively on the screenshots included in this document.

The screenshot provides a visual record of the automated enumeration process and its output. It should be interpreted as the discovery stage of the investigation rather than proof that any particular vulnerability was exploitable.

A critical distinction in security testing is that automated tools identify potential attack surfaces, not necessarily confirmed vulnerabilities. For example, a SUID executable may be legitimate, a writable directory may not be used by any privileged process, and a scheduled task may be safely configured despite appearing interesting in an enumeration report.

The findings generated by LinPEAS were therefore followed by manual checks to determine file ownership, permissions, script contents, execution context, and the relationship between each suspicious configuration and a privileged process.

Combining automated discovery with manual verification provided a more reliable basis for evaluating the target's security posture.

## Manual Enumeration

<img width="1281" height="885" alt="image" src="https://github.com/user-attachments/assets/20b24f32-6a28-45bc-bd7d-a8ea6dfdb8af" />

After the automated enumeration stage, additional commands were used to inspect the filesystem and system configuration directly.

The first command searched for SUID executables:

```bash
find / -perm -4000 -type f 2>/dev/null
```

The `/` argument instructs `find` to begin searching at the filesystem root. The `-perm -4000` condition identifies regular files with the SUID permission bit set, while `-type f` limits the results to regular files. The redirection `2>/dev/null` suppresses error messages, such as permission-denied notifications, that could otherwise clutter the output.

SUID permissions can be legitimate, particularly for system utilities that need to perform narrowly scoped privileged operations. However, an unexpected SUID interpreter or a custom executable with unsafe behavior can present a significant security risk.

The following commands were used to inspect directories that appeared relevant to the lab:

```bash
ls -ld /opt/lab/bin
ls -la /opt/lab/bin
ls -ld /opt/lab/scripts
ls -la /opt/lab/scripts
ls -ld /etc/update-motd.d
cat /etc/cron.d/lab-backup
cat /etc/cron.d/lab-rotate
cat /etc/cron.d/lab-agent
echo "$PATH"
```

These commands served several purposes.

The `ls -ld` commands display the permissions and ownership of the directories themselves. This is important because directory permissions determine whether a user can create, delete, or rename entries within a directory.

The `ls -la` commands display directory contents, including hidden entries, file ownership, permission bits, and filenames. Examining both a directory and its contents helps distinguish between a writable directory containing protected files and a protected directory containing writable files.

The `cat` commands display the contents of the lab's cron configuration files. These files identify scheduled tasks and provide information about the commands or scripts executed by those tasks.

Finally, `echo "$PATH"` displays the executable search path for the current shell. This variable is important because a command executed by name may be resolved using the directories listed in PATH, in their configured order.

<img width="1184" height="610" alt="image" src="https://github.com/user-attachments/assets/2e65567b-4d52-4668-9e7c-fd249dc77527" />

Additional checks focused on executable permissions, the contents of scripts, and the tools available within the lab environment:

```bash
cat /etc/profile.d/lab-path.sh
ls -l /opt/lab/bin/agent
ls -l /opt/lab/bin/python3
cat /opt/lab/bin/backup.sh
cat /opt/lab/scripts/rotate.sh
ls -la /opt/lab/tools
```

The PATH configuration file was inspected to understand how the lab environment configured executable lookup. The agent and Python paths were examined to determine whether the expected files existed and what permissions were assigned to them.

The backup and rotation scripts were reviewed to identify the operations they performed and determine whether their contents or locations could be modified by an unprivileged user.

The `/opt/lab/tools` directory was also examined because its contents were relevant to the sudo rule investigated in Phase 2.

This manual enumeration stage connected the findings from LinPEAS to specific system components. It provided the context needed to evaluate whether a potential weakness involved a privileged execution path, an unsafe permission assignment, or an executable that could be replaced or influenced by the initial user.

# Phase 1: Writable Directory and Root Cron Job

## Discovery

<img width="926" height="380" alt="image" src="https://github.com/user-attachments/assets/5e40714a-f135-48d0-af8c-3f10b56939a9" />

The first privilege-escalation investigation focused on the backup script and the scheduled task responsible for executing it.

The following commands were used to inspect the relevant configuration and files:

```bash
cat /etc/cron.d/lab-backup
ls -ld /opt/lab/bin
cat /opt/lab/bin/backup.sh
```

The cron configuration identified the scheduled backup task, while the directory listing and script contents provided information about the files involved in its execution.

Cron is a Linux scheduling mechanism that runs commands automatically at configured intervals. A cron entry in `/etc/cron.d/` generally specifies the execution schedule, the account under which the task should run, and the command to execute.

A scheduled task running as root can perform administrative operations without requiring a root user to initiate each execution manually. This is useful for legitimate system maintenance, but it can create a privilege-escalation vulnerability if an unprivileged user can modify a script that the privileged task subsequently executes.

The important security relationship is between the identity of the user who controls a file and the privileges of the process that executes it. If a script is writable by an ordinary user but is executed by a root-owned scheduled task, the script's contents may effectively determine which commands run with root privileges.

The directory permissions are also relevant. Write access to a parent directory may allow a user to replace or rename entries even when the permissions on an existing file appear restrictive. Both the directory and the script must therefore be evaluated when assessing the security of a scheduled task.

The discovery stage established the configuration being tested. The subsequent modification and verification stages were used to assess whether that configuration could result in privileged execution.

## Script Modification

The following script was used during the test:

```bash
cat > /opt/lab/bin/backup.sh <<'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootshell
chmod u+s /tmp/rootshell
echo "[V1] Backup cron payload executed"
EOF
chmod +x /opt/lab/bin/backup.sh
cat /opt/lab/bin/backup.sh
```

The script was designed to perform three operations.

First, it attempted to copy the system Bash executable to `/tmp/rootshell`. Second, it attempted to apply the SUID permission bit to the copied executable. Third, it printed a marker message to indicate that the test script had run.

The marker was intended to help distinguish execution of the test payload from ordinary output produced by the system. The copied executable was intended to provide a means of checking whether the scheduled task had created a file with elevated execution privileges.

The `#!/bin/bash` line identifies the interpreter that should execute the script. The `chmod +x` command adds executable permission to the script, and the final `cat` command displays the file contents for inspection.

The following shorter commands were also entered:

```bash
echo '#!/bin/bash' > /opt/lab/bin/backup.sh
echo 'cp /bin/bash /tmp/rootshell; chmod u+s /tmp/rootshell' >> /opt/lab/bin/backup.sh
```

These commands demonstrate an alternative way to write the test script by creating the first line and appending the command sequence.

<img width="1649" height="677" alt="image" src="https://github.com/user-attachments/assets/2d3d4d5c-65b2-4f9f-81a4-2832517fc7e7" />

The screenshot documents the script modification and provides a record of the test payload that was placed in the backup script.

This step illustrates why write permissions on privileged scripts are security-sensitive. If a privileged task executes a script whose contents can be changed by an unprivileged account, the user may be able to influence the commands performed by the privileged process.

The test was designed to assess this relationship in the controlled lab environment. The existence of the modified script alone, however, does not establish that the scheduled task executed it successfully or that the resulting file provided root-level access. Those conclusions require evidence from the verification stage.

## Verification

<img width="1596" height="828" alt="image" src="https://github.com/user-attachments/assets/8e15f197-a5ca-4d21-9849-7f43dcbe1702" />

After allowing time for the scheduled task to run, the resulting shell was tested. The screenshot records the observed result and shows root effective privileges.

This verification step was important because cron jobs execute according to their configured schedules rather than necessarily running immediately after a file is modified.

The expected sequence was that the scheduled task would execute the backup script, the script would create the copied Bash executable, and the SUID permission would be applied to that executable. If all relevant conditions were satisfied, executing the resulting file in the appropriate manner could demonstrate an effective-UID change.

The presence of a root effective UID is stronger evidence than merely observing a script modification. It demonstrates that the tested process was operating with elevated effective privileges at the time of the identity check.

The result supports the conclusion that the backup-task configuration allowed a privilege-escalation path under the conditions shown in the screenshot.

From a defensive perspective, the backup script should be owned by a trusted administrative account and protected against modification by unprivileged users. Its parent directory should also have restrictive permissions, and the cron configuration should execute only trusted scripts from controlled locations.

Temporary directories such as `/tmp` should not be used to store privileged SUID executables. A safer backup design would avoid creating executable copies with elevated permissions and would restrict the scheduled task to the minimum privileges required for its intended function.

# Phase 2: Sudo NOPASSWD Wildcard Using find

<img width="1306" height="588" alt="image" src="https://github.com/user-attachments/assets/867eb97b-2bf3-45ac-86fb-ab6dadb38e4b" />

This phase investigated a sudo rule involving the `find` utility and the lab tools directory.

The following command was used to test the configured permission:

```bash
sudo find /opt/lab/tools/ -exec /bin/bash -p \;
```

The `sudo` command requests execution under the identity authorized by the applicable sudo rule. The `find` utility searches a directory tree, while its `-exec` option allows it to execute another command as part of the search operation.

The `/bin/bash -p` portion invokes Bash in privileged mode. When Bash is started in a context where its real and effective identities differ, the `-p` option helps preserve the effective privileges rather than automatically discarding them under the conditions defined by Bash.

The security concern in this phase was not simply that the user could execute `find`. The important question was whether the sudo policy permitted a command with additional execution capabilities to run with root privileges and whether the permitted arguments could be used to exceed the intended scope of the rule.

A `NOPASSWD` rule removes the password prompt for the specific command or command specification covered by the policy. It does not, by itself, mean that the user has unrestricted sudo access. The actual scope depends on the rule, its argument restrictions, and the behavior of the permitted executable.

Wildcard-based sudo rules require particularly careful review because their matching behavior may be broader than administrators intend. Where a permitted utility can execute other programs, even a seemingly narrow command allowance may provide more authority than expected.

After the test, the `hostname` and `id` commands were used to check the target system and the resulting identity.

The hostname check confirmed which machine was being tested. The identity check was used to determine whether the command resulted in root-level execution rather than merely opening a shell under the original user's permissions.

The screenshot serves as the evidence for this phase. The final assessment should be based on the identity information actually displayed, including the effective UID and group memberships, rather than assuming that the presence of a sudo rule automatically proves a successful escalation.

The defensive recommendation is to avoid granting elevated execution to utilities that support arbitrary command execution unless the associated risks are fully understood and controlled. Sudo rules should specify the narrowest possible command, arguments, and execution context. Administrators should also test the effective policy and review whether a permitted utility can launch subprocesses or invoke an interpreter.

# Phase 3: World-Writable Cron Script

## Script Modification

<img width="1590" height="590" alt="image" src="https://github.com/user-attachments/assets/9bdfc31e-f4fd-4f2f-9091-cbd9398c0aaa" />

This phase examined the log-rotation script located at `/opt/lab/scripts/rotate.sh`.

Log rotation is a routine maintenance operation that prevents log files from consuming excessive disk space. A rotation script may rename, compress, archive, or remove old logs and create new files for ongoing logging.

When a rotation script is executed by a privileged scheduled task, its ownership and permissions become important security controls. An unprivileged user should not be able to modify a script that a root process executes.

The following commands were used to replace the contents of the rotation script during the test:

```bash
echo '#!/bin/bash' > /opt/lab/scripts/rotate.sh
echo 'cp /bin/bash /tmp/rootshell; chmod u+s /tmp/rootshell' >> /opt/lab/scripts/rotate.sh
```

The first command writes the interpreter declaration to the file, replacing its existing contents. The second command appends the test commands that attempt to create a copied Bash executable and apply the SUID permission bit.

The modification was intended to determine whether the scheduled rotation process would execute the altered script with elevated privileges.

The central weakness being investigated was the combination of script write access and privileged scheduled execution. If an ordinary user can modify the commands in a script that runs as root, the user may be able to influence the actions of the root process.

This is distinct from a script that is merely executable by all users. Execute permission determines whether a file can be run, whereas write permission determines whether its contents can be changed. The relevant security question is whether an untrusted user can change a file that a privileged process trusts.

The permissions on the parent directory must also be considered. A file may have restrictive write permissions while its containing directory allows an unprivileged user to replace or rename it.

## Verification

<img width="1601" height="779" alt="image" src="https://github.com/user-attachments/assets/74d110b5-e5d7-4267-84f0-b75a2f8d69ce" />

The screenshot documents the observed result after allowing the scheduled task sufficient time to run.

The verification stage was intended to establish whether the modified rotation script was executed and whether the resulting process or executable exhibited elevated privileges.

The distinction between modifying a script and confirming its execution is important. A successful file write establishes that the contents changed, but it does not establish that a cron task subsequently executed those contents. Likewise, observing a newly created file does not necessarily prove that the file can provide root privileges.

The strongest evidence is the identity output from the resulting process, supported by the relevant script and cron configuration. The screenshot should therefore be interpreted according to the specific output it contains.

If the effective identity shown is root, the test demonstrates that the configuration provided an escalation path under the conditions observed. If the screenshot only shows the script modification or a file's existence, the finding should instead be documented as a potential vulnerability or an incomplete verification.

The appropriate remediation is to make the rotation script writable only by trusted administrators, protect the containing directory, and ensure that the scheduled task references the intended script through a controlled path. Privileged maintenance scripts should also be reviewed for unsafe use of temporary files, environment variables, and executable search paths.

# Phase 4: Missing Agent Binary

## Initial Investigation

<img width="1607" height="511" alt="image" src="https://github.com/user-attachments/assets/d6e06841-4324-422e-af68-50bc2de31645" />

The fourth phase investigated a root-scheduled task that referenced `/opt/lab/bin/agent`.

During the initial enumeration, the expected agent executable was found to be absent. This observation was significant because the security of a scheduled task depends not only on the command it is configured to run, but also on who controls the executable that the command resolves to.

A missing executable does not automatically constitute a privilege-escalation vulnerability. The risk depends on whether an unprivileged user can create the missing file or otherwise influence the path used by the privileged task.

For example, if a root cron job references a fixed executable path and the parent directory is writable by an ordinary user, that user may be able to place a replacement executable at the expected location. If the cron job later executes that file as root, the executable's behavior may be determined by the unprivileged user.

Conversely, if the directory is protected and only root can create files within it, the absence of the executable may cause the task to fail without creating an escalation path.

The investigation therefore focused on the relationship between the scheduled command, the missing binary, the directory permissions, and the task's execution identity.

## Post-Wait Verification

<img width="1662" height="650" alt="image" src="https://github.com/user-attachments/assets/ff0de7dd-1c0f-46b0-bb84-2b1f4ed7f612" />

This screenshot documents the observed system state after the scheduled task had time to run.

The purpose of the post-wait check was to determine whether the task's execution produced a change that could be associated with the suspected missing-binary configuration.

A delayed verification step is appropriate for scheduled tasks because the task may run only at particular intervals. However, the elapsed time alone does not prove that the task executed, and a change in system state must be linked to the relevant task before it can be treated as evidence of successful exploitation.

A complete assessment of this vector should distinguish among three possibilities:

1. The scheduled task attempted to run the missing executable and failed.
2. The executable became available, but the task did not demonstrate elevated execution.
3. The task executed an executable that an unprivileged user could control, resulting in verified privileged execution.

The screenshot provides the evidence for the observed outcome. The finding should be classified according to that evidence rather than assuming that an absent executable necessarily results in privilege escalation.

To prevent this class of vulnerability, administrators should ensure that privileged scheduled tasks reference trusted executables in protected directories. Missing executables should be treated as configuration errors that require correction, not as files that unprivileged users can create on behalf of a privileged service.

File ownership, parent-directory permissions, and the exact command used by the scheduler should all be reviewed when assessing the security of this configuration.

# Phase 5: PATH Hijacking

<img width="1252" height="780" alt="image" src="https://github.com/user-attachments/assets/5b7a5fb8-9bf9-434b-902a-f8a92b61a81b" />

This phase examined the PATH environment variable and its role in locating executable programs.

PATH is a colon-separated list of directories that a shell or another program may search when a command is specified by name rather than by an absolute path. The order of these directories matters because a matching executable in an earlier directory may be selected before one in a later directory.

The investigation identified a configuration in which `/opt/lab/bin` appeared first in the PATH value being examined.

This arrangement can be problematic if a privileged script executes commands by name and an unprivileged user can create or modify executables in the directories searched by that script. Under those conditions, a command intended to invoke a trusted system utility may resolve to an unintended executable.

For example, the security risk arises when a privileged process searches an untrusted directory before trusted system locations and relies on PATH to select a program. If the process instead uses a trusted absolute executable path, that particular name-resolution risk is reduced.

However, the presence of a directory at the beginning of PATH does not independently prove that an exploitable condition exists. The investigator must determine which process uses the variable, whether the process runs with elevated privileges, whether it inherits the relevant PATH value, and whether an unprivileged user can influence the searched directory or the files within it.

The screenshot documents the PATH-related investigation and the test performed for this vector.

This phase highlights the importance of environment control in privileged execution. Environment variables can influence program behavior, and scripts that run as root should not rely on untrusted environment settings.

Defensive measures include using a known, restricted PATH for privileged scripts, specifying trusted absolute paths for executable commands, protecting all directories used by privileged processes, and avoiding the inheritance of environment values from untrusted users.

Administrators should also review how cron, sudo, service managers, and login scripts establish their environments, because different execution mechanisms may provide different environment variables and search paths.

# Phase 6: World-Writable MOTD Directory

## Script Preparation

<img width="1524" height="543" alt="image" src="https://github.com/user-attachments/assets/ff69ccbf-babc-47a6-a247-45f326e1f32b" />

This phase examined the system's Message of the Day (MOTD) configuration.

The MOTD is a message displayed to users during login on systems configured to provide one. Linux distributions may generate or assemble this message through scripts located in directories such as `/etc/update-motd.d/`.

Depending on the distribution and authentication configuration, these scripts may run during login or as part of the process that prepares the message shown to an incoming user. The privileges under which they execute depend on the specific implementation and how the scripts are invoked.

A writable MOTD script can become a security concern if it is executed by a privileged process and an unprivileged user is allowed to modify its contents. In that situation, the script may provide a route to influence actions performed during a later login.

The following script was prepared to test execution during a subsequent SSH login:

```bash
cat > /etc/update-motd.d/99-lab-pwn <<'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootshell
chmod u+s /tmp/rootshell
echo "[V6] MOTD payload executed"
EOF
chmod +x /etc/update-motd.d/99-lab-pwn
cat /etc/update-motd.d/99-lab-pwn
```

The script was designed to create a copied Bash executable, apply the SUID permission bit, and print a distinctive marker message.

The marker was particularly useful because it provided a visible indication that the test script had been invoked. Without a recognizable marker, it could be more difficult to distinguish the output of the test from other login messages.

The `chmod +x` command added executable permission to the newly created script, while the final `cat` command displayed its contents for confirmation.

This preparation step established the file used for the login-time test. However, file creation and executable permissions alone do not establish that the script will run with root privileges. The script's ownership, the permissions of its parent directory, and the login mechanism's execution context are all relevant to the outcome.

## Login Verification

<img width="922" height="839" alt="image" src="https://github.com/user-attachments/assets/4d4e6568-e32f-4a3a-877c-6bcbab1b0b30" />

After preparing the script, the SSH session was disconnected and re-established to test the behavior of the login process.

The login output contains the following marker:

```text
[V6] MOTD payload executed
```

The marker is evidence that the test script was executed in the context of the observed login sequence. This is more informative than simply confirming that the script exists because it connects the test file to an actual execution event.

The result was then examined further to determine whether the script's actions had affected the process's privileges.

<img width="971" height="437" alt="image" src="https://github.com/user-attachments/assets/51443d7e-deef-4ea7-b57f-d4eec3ec55dd" />

The verification output shows the hostname and `euid=0(root)`. The real UID remained associated with `bthomas`, while the effective UID was root.

The distinction between real and effective user IDs is important when interpreting Linux privilege-escalation results.

The real UID identifies the user associated with the process's original identity. The effective UID is used for many permission checks and can determine which resources the process is authorized to access.

A process with a real UID belonging to an ordinary user and an effective UID of zero is operating with root effective privileges, even though its original user identity has not changed.

The observed identity difference is consistent with a SUID-based privilege transition. In the context of this test, the marker and identity output provide separate pieces of evidence: the marker indicates that the MOTD test script ran, while the effective UID output indicates that the tested process had root effective privileges.

Together, these results support the conclusion that the MOTD configuration provided a privilege-escalation path under the conditions observed in the lab.

From a defensive perspective, MOTD scripts should be owned and controlled by trusted administrators. Unprivileged users must not be able to create or modify executable scripts in directories processed by privileged login components.

Administrators should also verify the actual MOTD implementation used by their distribution, remove unauthorized scripts, and audit login-time execution paths. Because these scripts may run automatically as users connect, unsafe permissions can expose a privileged execution path repeatedly rather than only during a manually initiated administrative operation.

# Phase 7: SUID Python

<img width="1452" height="922" alt="image" src="https://github.com/user-attachments/assets/42dd7662-36b2-440d-81f8-ac826d8ebaf7" />

The final exploitation phase examined a Python executable identified during enumeration with the SUID permission bit set.

Python is an interpreter capable of executing scripts, importing modules, accessing files, and launching subprocesses. A privileged interpreter can therefore have broader implications than a narrowly scoped executable designed to perform one administrative operation.

The SUID bit causes an executable to run with the effective identity of its owner under applicable conditions. When a program owned by root is executed with SUID enabled, the process may obtain an effective UID of zero. Operating-system restrictions and executable behavior can affect whether this transition actually occurs.

A SUID interpreter is particularly sensitive because an interpreter can execute a wide range of operations rather than being limited to one predefined administrative function.

The one-liner shown in the screenshot attempted to change the process identity to root and launch a privileged shell. The purpose of the test was to determine whether the SUID Python executable could preserve or obtain sufficient privileges to run commands as root.

The identity and hostname were checked with:

```bash
hostname
id
```

The hostname check confirmed the machine on which the test was performed. The `id` command provided information about the real and effective user and group identities associated with the resulting process.

For a successful transition to a fully root-identified process, the output would generally be expected to show `uid=0(root)` and `gid=0(root)` when both the user and primary group identities had changed. However, successful root execution does not always require both the real and effective IDs to be zero. The actual identity fields must be interpreted in the context of the test being performed.

It is also important to distinguish between an executable having the SUID bit set and that executable successfully providing privileged execution. The SUID permission may be ignored in certain execution contexts, and the interpreter or operating system may prevent the intended privilege transition.

The screenshot documents the SUID Python test, but the final conclusion must follow the actual output shown in the evidence. If the identity check confirms root privileges, the test demonstrates a successful escalation. If the command fails or the process retains the original effective identity, the result should be documented as an unsuccessful test of a potentially dangerous configuration.

The defensive recommendation is to remove unnecessary SUID permissions from interpreters and other general-purpose executables. Where privileged functionality is required, administrators should prefer narrowly scoped tools that perform only the necessary operation and validate their inputs.

Regular permission audits should identify unexpected SUID files, verify their ownership and intended purpose, and investigate any executable that does not match the organization's approved system configuration.

# Security Findings and Lessons Learned

The lab demonstrated how several different Linux configuration weaknesses can create opportunities for privilege escalation. Although the individual mechanisms differed, the underlying security problem was often similar: a privileged process relied on a file, executable, directory, or environment setting that was not adequately protected from an unprivileged user.

The findings should be interpreted according to the evidence collected during each phase. A suspicious permission is an indicator for further investigation, whereas a verified identity change provides direct evidence of an elevated execution context.

## 1. Writable Directories

Writable directories can create security risks when they contain scripts or executables used by privileged processes.

Directory permissions determine whether a user can create, remove, or rename entries within the directory. As a result, an unprivileged user may be able to influence which file a privileged process executes even if the existing executable itself is not directly writable.

The investigation of `/opt/lab/bin` and `/opt/lab/scripts` highlighted the importance of checking both directory permissions and the permissions of individual files.

**Lesson learned:** Privileged execution paths must be protected at every relevant filesystem level. Administrators should review file ownership, directory ownership, write permissions, and the possibility of file replacement.

## 2. Cron Jobs

Cron jobs allow commands to run automatically at predetermined intervals. This makes them useful for backups, log rotation, maintenance, and monitoring, but it also means that a vulnerable script can be executed repeatedly without direct intervention by an administrator.

A root cron job that executes a script writable by an ordinary user can turn a filesystem permission weakness into a privilege-escalation vulnerability.

The backup and rotation investigations demonstrated why scheduled tasks must be evaluated together with the files they execute.

**Lesson learned:** Root-scheduled scripts should be writable only by trusted administrators. Their parent directories and all dependencies should also be protected, and their execution paths should not rely on files that unprivileged users can replace.

## 3. Sudo Rules and Wildcard Permissions

Sudo provides a mechanism for granting controlled administrative access without sharing the root password. Its security depends on defining the permitted commands and arguments carefully.

A rule that permits a program with extensive functionality may grant more authority than the administrator intended. This is especially relevant when the permitted program can launch other commands, invoke interpreters, or operate on user-controlled paths.

The `find` investigation demonstrated the need to consider a command's full capabilities rather than evaluating only its primary purpose.

**Lesson learned:** Sudo rules should follow the principle of least privilege. Administrators should avoid broad wildcard specifications and unrestricted access to utilities that can execute arbitrary commands.

## 4. Missing Executables

A privileged scheduled task that references a missing executable may indicate an incomplete deployment or a configuration error.

The security impact depends on whether an unprivileged user can create or replace the executable at the expected path. If the path is protected, the missing file may simply cause the task to fail. If the path is writable by an unprivileged user, the task may be exposed to executable replacement.

**Lesson learned:** Privileged tasks should reference trusted executables in protected directories. Missing dependencies should be corrected by authorized administrators, and scheduled tasks should not depend on executable paths that ordinary users can populate.

## 5. PATH Configuration

PATH controls how programs locate executables specified by name. When a privileged script inherits an unsafe PATH or searches an untrusted directory before trusted system directories, an unprivileged user may be able to influence which executable runs.

The investigation of `/opt/lab/bin` highlighted the importance of understanding the order of directories in the executable search path and the identity of the process using that path.

**Lesson learned:** Privileged scripts should use a controlled PATH and trusted absolute executable paths where appropriate. Directories searched by privileged processes must not be writable by untrusted users.

## 6. MOTD Scripts

MOTD scripts can run as part of the login process and may be invoked automatically when users establish a session.

If an unprivileged user can modify a script that is executed by a privileged login component, the resulting execution may occur under an elevated identity.

The login marker and effective-UID verification in this phase demonstrated the importance of examining not only scheduled tasks but also scripts triggered by routine authentication events.

**Lesson learned:** Login-time scripts must be protected from unauthorized modification. Administrators should audit MOTD configuration, ownership, directory permissions, and the privileges under which login-related scripts execute.

## 7. SUID Binaries

SUID executables can perform operations using the effective identity of their owner. This behavior is sometimes necessary for legitimate system functions, but unexpected SUID permissions can expose powerful execution paths.

General-purpose interpreters deserve special scrutiny because they can perform many different operations and may be capable of launching subprocesses.

The SUID Python test emphasized the need to validate the actual runtime identity rather than assuming that the presence of the SUID bit guarantees successful root execution.

**Lesson learned:** SUID permissions should be limited to executables that require them. Administrators should remove unnecessary SUID bits, verify ownership, and investigate unusual or custom SUID executables.

## 8. Evidence-Based Vulnerability Reporting

One of the most important lessons from the lab was the need to separate discovery, testing, and verification.

Automated enumeration may identify a suspicious file or permission, but further analysis is required to determine whether it creates a viable attack path. Similarly, a modified script does not establish successful exploitation unless there is evidence that a privileged process executed the modification and produced the expected result.

A strong vulnerability report should document:

- The affected file, directory, executable, or configuration.
- The permissions and ownership that create the weakness.
- The privileged process or service involved.
- The test performed in the authorized environment.
- The observed output and resulting identity.
- The security impact if the weakness is confirmed.
- The remediation needed to prevent recurrence.

This approach makes the findings easier to reproduce, review, and prioritize. It also prevents potential vulnerabilities from being incorrectly reported as confirmed privilege escalations.

# Conclusion

This lab combined automated enumeration with manual inspection to investigate multiple Linux privilege-escalation mechanisms on the target system `ws-01`.

Beginning with the standard user account `bthomas`, the investigation used LinPEAS to identify potentially interesting system configurations and then examined relevant files, permissions, cron entries, sudo rules, executable paths, and login-time scripts.

The subsequent phases investigated a writable backup script executed by a root cron job, a sudo permission involving `find`, a writable rotation script, a scheduled task referencing a missing agent executable, PATH-based executable lookup, MOTD script execution, and a SUID Python interpreter.

The tests illustrated how privilege escalation can result from weaknesses in the relationships between user-controlled resources and privileged processes. A script does not need to be a system binary to create a security risk: if a privileged process executes a script that an ordinary user can modify, the script can become an indirect mechanism for influencing privileged operations.

Similarly, sudo rules must be evaluated according to the complete capabilities of the permitted program, and SUID permissions must be assessed according to the behavior of the executable and the resulting process identity.

The LinPEAS report and terminal screenshots provide the supporting evidence for the investigation. Together, they document the enumeration process, the configurations examined, the tests performed, and the observed outcomes.

The final security assessment should distinguish confirmed privilege escalation from potential vulnerabilities that require additional verification. Where the evidence shows an effective UID of zero, that identity change provides a clear indication of elevated execution privileges. Where the evidence shows only a suspicious configuration or a modified file, the finding should be reported at the level supported by the available output.

The overall conclusion is that secure Linux administration requires careful control of filesystem permissions, scheduled tasks, sudo policies, executable search paths, login-time scripts, and SUID binaries. Enforcing least privilege, protecting privileged execution paths, and validating system configurations can significantly reduce the risk of an unprivileged user obtaining unauthorized root access.

This lab reinforced the value of combining automated tools with manual analysis and evidence-based reporting. Effective privilege-escalation assessment depends not only on identifying weaknesses, but also on understanding their technical implications, verifying their impact, and recommending practical remediation measures.