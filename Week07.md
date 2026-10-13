
SEC-335 Linux Privilege Escalation Lab: Vulnerability, Discovery & Exploitation Guide

# SEC-335 Linux Privilege Escalation Lab: Vulnerability, Discovery & Exploitation Guide

## Objective

The objective of this lab was to enumerate a Linux system, identify potential privilege-escalation vulnerabilities, test the identified vectors, and document the results with terminal screenshots. The investigation included automated enumeration with LinPEAS and manual inspection of SUID binaries, sudo permissions, writable directories and scripts, scheduled tasks, and PATH configuration.

## Lab Environment

| Item                  | Value            |
| --------------------- | ---------------- |
| Target hostname       | `ws-01`          |
| Target IP             | `192.168.3.205`  |
| SSH port              | `10001`          |
| Initial user          | `bthomas`        |
| Initial user ID       | `1004`           |
| Enumeration tool      | LinPEAS          |
| Verification commands | `hostname`, `id` |

# Phase 0: Preparation and Enumeration

The initial phase established an SSH connection to the target, confirmed the current user and hostname, inspected sudo permissions, and enumerated potential privilege-escalation vectors.

### Initial Access and Sudo Permissions

<img width="1347" height="565" alt="Initial access, hostname, id, and sudo permissions" src="[https://github.com/user-attachments/assets/0dc7e721-f1f1-4bfc-abf5-7ea4391ecbc9](https://github.com/user-attachments/assets/0dc7e721-f1f1-4bfc-abf5-7ea4391ecbc9)" />

The screenshot documents the initial session, the target hostname, the current user identity, and the output of `sudo -l`. The sudo configuration was particularly important because it revealed a potentially exploitable rule involving `find`.

### LinPEAS Enumeration

[View the full LinPEAS output](https://github.com/Christopher-Lavalette/SEC-335/blob/main/LinPEAS-ng_Output_Lavalette.txt)

<img width="1185" height="872" alt="SUID binary enumeration" src="[https://github.com/user-attachments/assets/8969f83c-4d3c-4617-a1ee-6e83176b2b36](https://github.com/user-attachments/assets/8969f83c-4d3c-4617-a1ee-6e83176b2b36)" />

LinPEAS was used to automate the search for potentially insecure configurations. Its results were considered alongside manual enumeration to identify areas requiring further investigation.

### Manual Enumeration

<img width="1281" height="885" alt="Manual enumeration of SUID files, writable directories, cron jobs, and PATH" src="[https://github.com/user-attachments/assets/20b24f32-6a28-45bc-bd7d-a8ea6dfdb8af](https://github.com/user-attachments/assets/20b24f32-6a28-45bc-bd7d-a8ea6dfdb8af)" />

The following commands were used to inspect SUID binaries, directory permissions, scheduled tasks, and the system PATH:

```
find / -perm -4000 -type f 2>/dev/null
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

These checks identified several areas for further investigation, including writable directories, scripts executed by scheduled root tasks, a missing agent executable, and a SUID Python binary.

<img width="1184" height="610" alt="Additional manual enumeration of PATH configuration, scripts, and tools" src="[https://github.com/user-attachments/assets/2e65567b-4d52-4668-9e7c-fd249dc77527](https://github.com/user-attachments/assets/2e65567b-4d52-4668-9e7c-fd249dc77527)" />

Additional commands inspected the PATH configuration, executable permissions, script contents, and available tools:

```
cat /etc/profile.d/lab-path.sh
ls -l /opt/lab/bin/agent
ls -l /opt/lab/bin/python3
cat /opt/lab/bin/backup.sh
cat /opt/lab/scripts/rotate.sh
ls -la /opt/lab/tools
```

The enumeration findings provided the basis for the privilege-escalation tests documented in the following phases.

# Phase 1: Writable Directory and Root Cron Job

## Objective

Investigate whether a writable directory and a script executed by a root-owned cron job could allow privilege escalation.

### Discovery

<img width="926" height="380" alt="Backup cron configuration and script permissions" src="[https://github.com/user-attachments/assets/5e40714a-f135-48d0-af8c-3f10b56939a9](https://github.com/user-attachments/assets/5e40714a-f135-48d0-af8c-3f10b56939a9)" />

The following commands inspected the scheduled task, the permissions of `/opt/lab/bin`, and the current backup script:

```
cat /etc/cron.d/lab-backup
ls -ld /opt/lab/bin
cat /opt/lab/bin/backup.sh
```

The cron configuration showed that the backup script was scheduled to run as root. The directory permissions were then examined to determine whether the initial user could modify the script.

### Script Modification

The following commands were used during the test to replace the backup script with a payload that attempted to create a SUID Bash executable:

```
cat > /opt/lab/bin/backup.sh <<'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootshell
chmod u+s /tmp/rootshell
echo "[V1] Backup cron payload executed"
EOF
chmod +x /opt/lab/bin/backup.sh
cat /opt/lab/bin/backup.sh
```

<img width="1649" height="677" alt="Backup script modification before waiting for cron execution" src="[https://github.com/user-attachments/assets/2d3d4d5c-65b2-4f9f-81a4-2832517fc7e7](https://github.com/user-attachments/assets/2d3d4d5c-65b2-4f9f-81a4-2832517fc7e7)" />

A shorter version of the script-writing commands was also used:

```
echo '#!/bin/bash' > /opt/lab/bin/backup.sh
echo 'cp /bin/bash /tmp/rootshell; chmod u+s /tmp/rootshell' >> /opt/lab/bin/backup.sh
```

### Verification

<img width="1596" height="828" alt="V1 verification showing network listeners, hostname, and root effective identity" src="[https://github.com/user-attachments/assets/8e15f197-a5ca-4d21-9849-7f43dcbe1702](https://github.com/user-attachments/assets/8e15f197-a5ca-4d21-9849-7f43dcbe1702)" />

After waiting for the scheduled task, the resulting executable was tested. The captured output showed `euid=0(root)`, demonstrating effective root privileges in the resulting shell.

The screenshot provides evidence of elevated privileges. The cron configuration and script contents provide the context for the tested attack path.

# Phase 2: Sudo NOPASSWD Wildcard and `find`

## Objective

Investigate the sudo rule permitting the use of `find` against files in `/opt/lab/tools/`.

### Exploitation and Verification

<img width="1306" height="588" alt="Sudo find command and root identity verification" src="[https://github.com/user-attachments/assets/867eb97b-2bf3-45ac-86fb-6dadb38e4b](https://github.com/user-attachments/assets/867eb97b-2bf3-45ac-86fb-6dadb38e4b)" />

The following command was used to test the sudo configuration:

```
sudo find /opt/lab/tools/ -exec /bin/bash -p \;
```

The command opened a privileged Bash shell under the lab's sudo configuration. The `hostname` and `id` commands were then used to verify the target and resulting identity.

The screenshot documents the command and the verification output for this vector.

# Phase 3: World-Writable Cron Script

## Objective

Investigate whether the root-scheduled rotation script could be modified because of its file permissions.

### Script Modification

<img width="1590" height="590" alt="V3 rotation script modification before waiting for cron execution" src="[https://github.com/user-attachments/assets/9bdfc31e-f4fd-4f2f-9091-cbd9398c0aaa](https://github.com/user-attachments/assets/9bdfc31e-f4fd-4f2f-9091-cbd9398c0aaa)" />

The following commands replaced the rotation script with a payload intended to create a SUID Bash executable:

```
echo '#!/bin/bash' > /opt/lab/scripts/rotate.sh
echo 'cp /bin/bash /tmp/rootshell; chmod u+s /tmp/rootshell' >> /opt/lab/scripts/rotate.sh
```

The cron schedule was checked during enumeration to establish that the script was configured to run as root.

### Verification

<img width="1601" height="779" alt="V3 post-wait privilege-escalation verification" src="[https://github.com/user-attachments/assets/74d110b5-e5d7-4267-84f0-b75a2f8d69ce](https://github.com/user-attachments/assets/74d110b5-e5d7-4267-84f0-b75a2f8d69ce)" />

After waiting for the scheduled task, the resulting shell was tested. The screenshot documents the post-wait result for the rotation-script vector.

# Phase 4: Missing Agent Binary

## Objective

Investigate the scheduled root task that referenced `/opt/lab/bin/agent`, which was initially absent during enumeration.

### Initial Investigation

<img width="1607" height="511" alt="V4 missing agent binary investigation and preparation" src="[https://github.com/user-attachments/assets/d6e06841-4324-422e-af68-50bc2de31645](https://github.com/user-attachments/assets/d6e06841-4324-422e-af68-50bc2de31645)" />

The cron configuration and the missing executable were examined to determine whether the scheduled task referenced a path that the initial user could populate.

### Post-Wait Verification

<img width="1662" height="650" alt="V4 post-wait verification of the agent binary vector" src="[https://github.com/user-attachments/assets/ff0de7dd-1c0f-46b0-bb84-2b1f4ed7f612](https://github.com/user-attachments/assets/ff0de7dd-1c0f-46b0-bb84-2b1f4ed7f612)" />

The screenshot documents the result after the scheduled task had time to run. The evidence should be interpreted together with the initial missing-file finding and the actual verification output.

# Phase 5: PATH Hijacking

## Objective

Investigate whether the PATH configuration and writable `/opt/lab/bin` directory could allow an executable to be resolved from an attacker-controlled location.

### Investigation and Testing

<img width="1252" height="780" alt="V5 PATH hijacking investigation and testing" src="[https://github.com/user-attachments/assets/5b7a5fb8-9bf9-434b-902a-f8a92b61a81b](https://github.com/user-attachments/assets/5b7a5fb8-9bf9-434b-902a-f8a92b61a81b)" />

The enumeration phase showed that `/opt/lab/bin` appeared at the beginning of the PATH. This configuration was investigated because privileged scripts that invoke commands without absolute paths can be vulnerable to executable hijacking if their environment and permissions permit it.

A successful PATH-hijacking result requires evidence that the relevant privileged execution actually resolves and runs the planted executable. The screenshot should therefore be evaluated based on its displayed command and verification output.

# Phase 6: World-Writable MOTD Directory

## Objective

Investigate whether the writable `/etc/update-motd.d` directory could allow a script to execute during a subsequent SSH login.

### Script Preparation

<img width="1524" height="543" alt="V6 MOTD payload preparation before disconnecting" src="[https://github.com/user-attachments/assets/ff69ccbf-babc-47a6-a247-45f326e1f32b](https://github.com/user-attachments/assets/ff69ccbf-babc-47a6-a247-45f326e1f32b)" />

The following commands created an MOTD script that attempted to create a SUID Bash executable and print a marker indicating execution:

```
cat > /etc/update-motd.d/99-lab-pwn <<'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootshell
chmod u+s /tmp/rootshell
echo "[V6] MOTD payload executed"
EOF
chmod +x /etc/update-motd.d/99-lab-pwn
cat /etc/update-motd.d/99-lab-pwn
```

The SSH session was then disconnected and re-established to test whether the MOTD script executed during login.

### Login Verification

<img width="922" height="839" alt="V6 MOTD payload executed during SSH login" src="[https://github.com/user-attachments/assets/4d4e6568-e32f-4a3a-877c-6bcbab1b0b30](https://github.com/user-attachments/assets/4d4e6568-e32f-4a3a-877c-6bcbab1b0b30)" />

The login output includes the marker:

```
[V6] MOTD payload executed
```

This provides evidence that the MOTD payload ran during the login sequence.

<img width="971" height="437" alt="V6 root effective identity and target hostname verification" src="[https://github.com/user-attachments/assets/51443d7e-deef-4ea7-b57f-d4eec3ec55dd](https://github.com/user-attachments/assets/51443d7e-deef-4ea7-b57f-d4eec3ec55dd)" />

The verification output showed the target hostname and `euid=0(root)` when the resulting shell was tested. This demonstrates effective root privileges, although the real UID remained `bthomas`.

# Phase 7: SUID Python

## Objective

Investigate the SUID Python executable discovered during enumeration and test whether it could be used to obtain root privileges.

### Exploitation Test

<img width="1452" height="922" alt="V7 SUID Python one-line test" src="[https://github.com/user-attachments/assets/42dd7662-36b2-440d-81f8-ac826d8ebaf7](https://github.com/user-attachments/assets/42dd7662-36b2-440d-81f8-ac826d8ebaf7)" />

The Python one-liner shown in the screenshot was used to attempt to change the process identity to root and launch a privileged shell. The relevant verification commands were:

```
hostname
id
```

For this vector, successful verification should show `uid=0(root)` and `gid=0(root)` if both identity changes succeed. The screenshot should be used to document the actual result rather than assuming success from the command alone.

# Security Findings and Lessons Learned

The enumeration and testing process demonstrated why Linux privilege boundaries depend on secure permissions, careful sudo configuration, and trustworthy execution paths.

The key areas investigated were:

1. **Writable directories used by privileged tasks:** A writable directory can create risk when it contains scripts or executables invoked by root.

2. **Cron job security:** Root-scheduled scripts must not be modifiable by unprivileged users.

3. **Sudo command restrictions:** Wildcard rules and commands that can execute other programs require careful review.

4. **Missing executables:** A privileged scheduled task should not reference an executable path that an unprivileged user can create or replace.

5. **PATH configuration:** Privileged scripts should use trusted paths and avoid unsafe environment-dependent command resolution.

6. **MOTD script permissions:** Login-time scripts must be protected from modification by unprivileged users.

7. **SUID binaries:** Executables with the SUID bit require careful auditing, particularly interpreters and other programs capable of launching subprocesses.

# Conclusion

This lab combined automated enumeration with manual inspection to identify and investigate potential Linux privilege-escalation paths. The findings were tested through the lab's scheduled tasks, sudo configuration, PATH settings, MOTD scripts, and SUID Python executable. Screenshots and command output document the investigation and the observed results. For each vector, the distinction between identifying a potential weakness and verifying successful privilege escalation is important: the final evidence must support the specific outcome claimed. This lab reinforces the importance of restrictive file permissions, secure cron configurations, narrowly scoped sudo rules, controlled execution environments, and auditing privileged executables.
