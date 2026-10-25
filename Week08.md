# SEC-335: Living Off the Land on Linux – Host Enumeration

**Name:** Christopher Lavalette  
**Course:** SEC-335  
**Assigned Container:** ws-15  
**Operating System:** Ubuntu 22.04.5 LTS  
**Username:** bthomas  
**Date:** October 24, 2026

## Objective

The purpose of this lab is to use native Linux commands to enumerate a system and collect information that could be useful to an attacker. The assignment involves collecting information about users, permissions, running processes, network connections, installed software, security configurations, and possible privilege escalation opportunities. Each enumeration command saves its output to a separate text file inside `/tmp/enumeration/`. The lab also includes researching five additional Linux enumeration commands, writing a Bash script to automate the enumeration process, and compressing the collected results using TAR, GZIP, ZIP, and 7z.

## Lab Environment

I connected to my assigned Ubuntu container through the SEC-335 jump host.

**SSH Command:**

```bash
ssh -p 10015 bthomas@192.168.3.205
```

**Screenshot:**

<img width="1060" height="879" alt="image" src="https://github.com/user-attachments/assets/3dff318d-bcf6-449d-9be6-cc1d8375b7bf" />

### Verifying the Environment

**Commands:**

```bash
whoami
id
hostname
cat /etc/os-release
sudo -l
```

**Results:**

```text
Username: bthomas
UID: 1004
GID: 1004
Additional Group: lab (1011)
Hostname: ws-15
Operating System: Ubuntu 22.04.5 LTS
```

The `sudo -l` command showed the following permission:

```text
(ALL) NOPASSWD: /usr/bin/find /opt/lab/tools/*
```

This indicates that the `bthomas` account can execute a restricted `find` command with elevated privileges without entering a password.

An attacker could investigate this permission because misconfigured sudo rules can create privilege escalation opportunities. However, this permission does not provide unrestricted sudo access.

**MITRE ATT&CK:** T1548.003 – Sudo and Sudo Caching

**Screenshot:**

<img width="1319" height="703" alt="image" src="https://github.com/user-attachments/assets/4936ec88-1902-48d2-bf69-16a802c72332" />

### Creating the Enumeration Directory

**Command:**

```bash
mkdir -p /tmp/enumeration
```

I created `/tmp/enumeration/` to store the output of the 32 enumeration commands.

**Screenshot:**

<img width="1053" height="374" alt="image" src="https://github.com/user-attachments/assets/c208f9bd-5177-443e-9af1-e6045b5d9103" />

# Part 1: Linux Host Enumeration

## 1. Current User, Groups, and Privileges

**Command:**

```bash
{ id; groups; sudo -n -l; } > /tmp/enumeration/01_identity.txt 2>&1
```

**Output File:** `01_identity.txt`

**Screenshot:**

<img width="1144" height="622" alt="image" src="https://github.com/user-attachments/assets/439e8fb3-a815-4f6e-88d5-3d3f27587f17" />

**Attacker Analysis:**

This command identifies the current user's UID, GID, group memberships, and available sudo permissions.

On ws-15, the `bthomas` account has UID `1004` and belongs to the `lab` group. The sudo configuration also allows a restricted `find` command to execute without a password.

An attacker could use this information to identify accessible resources and investigate possible privilege escalation paths.

**MITRE ATT&CK:** T1033 – System Owner/User Discovery; T1069.001 – Local Groups

## 2. Running Processes

**Command:**

```bash
ps auxww > /tmp/enumeration/02_processes.txt 2>&1
```

**Output File:** `02_processes.txt`

**Screenshot:**

<img width="1607" height="973" alt="image" src="https://github.com/user-attachments/assets/bdf95270-8e60-4f02-9e33-7a471e2e527c" />

**Attacker Analysis:**

The `ps auxww` command displays running processes, including process IDs, usernames, resource usage, and command lines.

An attacker could examine the output to identify running applications, administrative processes, and potentially vulnerable services.

Processes running under privileged accounts may be particularly interesting because they could expose additional attack opportunities.

**MITRE ATT&CK:** T1057 – Process Discovery

## 3. Network Connections and Listening Ports

**Command:**

```bash
{ ss -tulpen; ss -tunap; } > /tmp/enumeration/03_sockets.txt 2>&1
```

**Output File:** `03_sockets.txt`

**Screenshot:**

<img width="1593" height="932" alt="image" src="https://github.com/user-attachments/assets/ee4bc529-5b46-4ff2-bf62-5e915ce95cbc" />

**Attacker Analysis:**

The `ss` utility identifies listening ports and active TCP and UDP connections.

An attacker could use the output to determine which network services are available and identify connections to other systems.

The local and remote addresses can help reveal possible communication paths. Some process information may be unavailable without elevated privileges.

**MITRE ATT&CK:** T1049 – System Network Connections Discovery

## 4. Running Services

**Command:**

```bash
{ systemctl list-units --type=service --all --no-pager; service --status-all; } > /tmp/enumeration/04_services.txt 2>&1
```

**Output File:** `04_services.txt`

**Screenshot:**

<img width="1590" height="957" alt="image" src="https://github.com/user-attachments/assets/207cb3a7-8eb7-441f-bde5-13b0896496ef" />

**Attacker Analysis:**

These commands attempt to identify installed and running services.

An attacker could examine service names and operational states to identify applications that may contain vulnerabilities or insecure configurations.

Since ws-15 is a Linux container, some systemd commands may not function normally. Any errors should be documented as limitations of the environment.

**MITRE ATT&CK:** T1007 – System Service Discovery

## 5. Local User Accounts

**Command:**

```bash
getent passwd > /tmp/enumeration/05_users.txt 2>&1
```

**Output File:** `05_users.txt`

**Screenshot:**

<img width="1222" height="959" alt="image" src="https://github.com/user-attachments/assets/2a72656e-4394-410e-a399-f272e551f716" />

**Attacker Analysis:**

The `getent passwd` command identifies local accounts and displays their usernames, UIDs, GIDs, home directories, and configured login shells.

An attacker could use this information to distinguish regular users from service accounts and identify accounts that may be useful for further access.

Accounts with interactive shells may be particularly relevant when investigating potential login opportunities.

**MITRE ATT&CK:** T1087.001 – Local Account Discovery

## 6. Local Groups

**Command:**

```bash
getent group > /tmp/enumeration/06_groups.txt 2>&1
```

**Output File:** `06_groups.txt`

**Screenshot:**

<img width="857" height="889" alt="image" src="https://github.com/user-attachments/assets/5b281424-fa78-4b1d-b081-41076f8ef255" />

**Attacker Analysis:**

This command identifies local groups, their group IDs, and explicitly listed members.

An attacker could examine the output to identify privileged groups or groups that provide access to sensitive resources.

Group memberships may reveal opportunities to access files or directories that would otherwise be restricted.

**MITRE ATT&CK:** T1069.001 – Permission Groups Discovery: Local Groups

## 7. Sudo Group Members

**Command:**

```bash
{ getent group sudo; id tcarpenter; id rnovelli; id nkatz; } > /tmp/enumeration/07_sudo_members.txt 2>&1
```

**Output File:** `07_sudo_members.txt`

**Screenshot:**

<img width="1273" height="303" alt="image" src="https://github.com/user-attachments/assets/787e68cc-10cc-4693-8676-1cf95aa9bf62" />

**Attacker Analysis:**

The command identifies accounts associated with the sudo group and displays their group memberships.

The SEC-335 access information identifies `tcarpenter`, `rnovelli`, and `nkatz` as sudo users.

An attacker could use this information to identify accounts that potentially have elevated administrative permissions.

**MITRE ATT&CK:** T1069.001 – Permission Groups Discovery: Local Groups

## 8. Network Configuration

**Command:**

```bash
{ ip -br address; ip route; cat /etc/resolv.conf; } > /tmp/enumeration/08_network.txt 2>&1
```

**Output File:** `08_network.txt`

**Screenshot:**

<img width="1180" height="711" alt="image" src="https://github.com/user-attachments/assets/f6cdb01b-2b1c-4ce9-87c1-e193d8e6e512" />

**Attacker Analysis:**

These commands display network interfaces, assigned IP addresses, routing information, and configured DNS resolvers.

An attacker could use this information to understand the system's network connectivity and determine how the container communicates with other systems.

Routing information may also reveal potential paths to additional network resources.

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 9. Firewall Configuration

**Command:**

```bash

{ cat /etc/default/ufw; cat /etc/ufw/ufw.conf; } >> /tmp/enumeration/09_firewall.txt 2>&1

sudo bash -c '{ ufw status verbose; iptables -S; nft list ruleset; } > /tmp/enumeration/09_firewall.txt 2>&1'

```

**Output File:** `09_firewall.txt`

**Screenshot:**

<img width="1175" height="941" alt="image" src="https://github.com/user-attachments/assets/f702e968-bb2b-45e7-9df7-2b8b26d1c21b" />

<img width="1446" height="521" alt="image" src="https://github.com/user-attachments/assets/29558113-85bd-4fa6-ab48-fb77605b19e4" />


**Attacker Analysis:**

These commands attempt to identify firewall rules and network filtering policies.

An attacker could use this information to determine which types of network traffic are permitted or blocked.

Some firewall utilities may require administrative privileges or may not be installed inside the container. In this case, the command ran shows simple UFW config settings, with another screenshot showing the UFW config permissions visible with root access. 

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 10. ARP and Neighbor Table

**Command:**

```bash
ip neigh show > /tmp/enumeration/10_neighbors.txt 2>&1
```

**Output File:** `10_neighbors.txt`

**Screenshot:**

<img width="856" height="307" alt="image" src="https://github.com/user-attachments/assets/5f1e0005-1f55-44af-8bf9-b8abaf5f8fc0" />

**Attacker Analysis:**

The `ip neigh show` command displays neighboring network devices known to the system.

The output may contain IP addresses, MAC addresses, and neighbor connection states.

An attacker could use this information to identify other systems on the local network and better understand the surrounding network environment.

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 11. SMB Sessions

**Command:**

```bash
sudo bash -c '{ smbstatus; cat /proc/fs/cifs/DebugData; } > /tmp/enumeration/11_smb.txt 2>&1'

```

**Output File:** `11_smb.txt`

**Screenshot:**

<img width="1479" height="679" alt="image" src="https://github.com/user-attachments/assets/73ea3617-ded3-4554-9d0c-f693fa3c8474" />

**Attacker Analysis:**

These commands attempt to identify SMB sessions and CIFS network connections.

An attacker could use this information to discover shared network resources and identify connections to other systems.

If SMB is not installed or configured, the commands may return errors or no session information. "Sudo apt install smbstatus" was used to install the prerequisites needed to run this enumeration command. 

Root access was needed to use the smbstatus command used in this particular enumeration attempt. 

**MITRE ATT&CK:** T1049 – System Network Connections Discovery

## 12. System Information

**Command:**

```bash
{ uname -a; hostnamectl; cat /etc/os-release; } > /tmp/enumeration/12_system.txt 2>&1
```

**Output File:** `12_system.txt`

**Screenshot:**

<img width="1271" height="614" alt="image" src="https://github.com/user-attachments/assets/7696403f-ae3b-4b0d-bc43-e1b6572cfede" />

**Attacker Analysis:**

These commands identify the operating system, hostname, kernel, and architecture.

The operating system was confirmed as Ubuntu 22.04.5 LTS.

An attacker could use this information to research vulnerabilities associated with specific operating system and kernel versions.

**MITRE ATT&CK:** T1082 – System Information Discovery

## 13. Sudo Privileges

**Command:**

```bash
sudo -n -l > /tmp/enumeration/13_sudo_policy.txt 2>&1
```

**Output File:** `13_sudo_policy.txt`

**Screenshot:**

<img width="1039" height="446" alt="image" src="https://github.com/user-attachments/assets/36bfdcce-e428-41cd-9923-31f380be3b4f" />

**Attacker Analysis:**

The `sudo -l` command identifies programs that the current user is authorized to execute with elevated privileges.

On ws-15, `bthomas` has a restricted passwordless sudo permission involving the `find` utility.

An attacker could investigate whether delegated commands can be misused to perform privileged operations.

**MITRE ATT&CK:** T1548.003 – Sudo and Sudo Caching

## 14. Logged-In Users and Login History

**Command:**

```bash
{ who; w; last -n 20; lastb -n 20; } > /tmp/enumeration/14_sessions.txt 2>&1
```

**Output File:** `14_sessions.txt`

**Screenshot:**

<img width="1119" height="588" alt="image" src="https://github.com/user-attachments/assets/f4dadfb9-001b-4643-8454-f6a5d752735c" />

**Attacker Analysis:**

These commands identify active sessions and historical login activity.

The output may include usernames, login timestamps, remote addresses, and failed login attempts.

An attacker could use this information to understand account activity and determine when administrators typically access the system.

**MITRE ATT&CK:** T1033 – System Owner/User Discovery

## 15. Shell History

**Command:**

```bash
{ ls -la ~/.bash_history ~/.zsh_history; tail -n 30 ~/.bash_history; } > /tmp/enumeration/15_history.txt 2>&1
```

**Output File:** `15_history.txt`

**Screenshot:**

<img width="1408" height="829" alt="image" src="https://github.com/user-attachments/assets/28a09f5d-df5e-420e-8c1c-73edd3e66a9e" />

**Attacker Analysis:**

Shell history may reveal previously executed commands, accessed directories, and administrative activity.

An attacker could examine command history to identify useful system information or accidentally exposed credentials.

Passwords, tokens, or other sensitive information must be removed from the output before publishing it to GitHub.

**MITRE ATT&CK:** T1552.003 – Unsecured Credentials: Bash History

## 16. Environment Variables

**Command:**

```bash
{ env; ps -eo pid,user,comm; } > /tmp/enumeration/16_environment.txt 2>&1
```

**Output File:** `16_environment.txt`

**Screenshot:**

<img width="1580" height="918" alt="image" src="https://github.com/user-attachments/assets/48b92a02-7bea-4a59-bcff-7b347b23dae1" />

**Attacker Analysis:**

The `env` command displays environment variables, while `ps` identifies running processes and their owners.

Environment variables can reveal application configuration, executable search paths, usernames, and potentially sensitive values.

An attacker could use this information to understand how applications are configured and identify possible weaknesses.

**MITRE ATT&CK:** T1082 – System Information Discovery

## 17. SUID and SGID Files

**Command:**

```bash
find /usr /bin /sbin /opt -type f \( -perm -4000 -o -perm -2000 \) -print > /tmp/enumeration/17_suid_sgid.txt 2>&1
```

**Output File:** `17_suid_sgid.txt`

**Screenshot:**

<img width="1304" height="272" alt="image" src="https://github.com/user-attachments/assets/4bea5aba-c9e7-40fd-9746-9ee588d04861" />

**Attacker Analysis:**

The `find` command searches for files with SUID or SGID permissions. These permissions allow certain programs to execute with the privileges of their owner or group rather than the user running them.

An attacker could examine the results to identify unusual privileged executables. If a program with elevated permissions contains a vulnerability or insecure configuration, it could potentially provide an opportunity for privilege escalation.

**MITRE ATT&CK:** T1548.001 – Abuse Elevation Control Mechanism: Setuid and Setgid

## 18. File Capabilities

**Command:**

```bash
getcap -r /usr /bin /sbin /opt > /tmp/enumeration/18_capabilities.txt 2>&1
```

**Output File:** `18_capabilities.txt`

**Screenshot:**

<img width="1575" height="600" alt="image" src="https://github.com/user-attachments/assets/d1aeda50-f529-4713-8828-8c80fb3a05c5" />

**Attacker Analysis:**

The `getcap` command identifies files that have Linux capabilities assigned to them. Capabilities allow programs to perform specific privileged operations without necessarily requiring full root privileges.

An attacker could examine capabilities such as `cap_setuid` or `cap_dac_override` to identify executables with potentially sensitive permissions.

**MITRE ATT&CK:** T1548 – Abuse Elevation Control Mechanism

## 19. Scheduled Tasks

**Command:**

```bash
{ ls -la /etc/cron*; crontab -l; systemctl list-timers --all --no-pager; } > /tmp/enumeration/19_scheduled_tasks.txt 2>&1
```

**Output File:** `19_scheduled_tasks.txt`

**Screenshot:**

<img width="1534" height="882" alt="image" src="https://github.com/user-attachments/assets/00f204c1-347f-4edb-aa5d-a1fa07f3b1d6" />

<img width="1512" height="886" alt="image" src="https://github.com/user-attachments/assets/c2ae2d91-8fd5-4145-a993-784e5d130928" />


**Attacker Analysis:**

These commands identify cron jobs and systemd timers that execute automatically.

An attacker could examine scheduled tasks to determine whether scripts are executed with elevated privileges. If a scheduled task references a file that can be modified by a standard user, it could create an opportunity for privilege escalation.

The results may also reveal recurring administrative operations and system maintenance activities.

**MITRE ATT&CK:** T1053.003 – Scheduled Task/Job: Cron

## 20. Security Software and Monitoring Tools

**Command:**

```bash
{ ps auxww | grep -Ei 'auditd|falco|osquery|wazuh|clamd|apparmor|crowdstrike|sentinel|defender'; dpkg -l | grep -Ei 'auditd|falco|osquery|wazuh|clamav|apparmor'; } > /tmp/enumeration/20_security_agents.txt 2>&1
```

**Output File:** `20_security_agents.txt`

**Screenshot:**

<img width="1575" height="502" alt="image" src="https://github.com/user-attachments/assets/135b3723-786a-485a-84ba-b584fb307ba9" />

**Attacker Analysis:**

These commands search for common security monitoring applications among running processes and installed packages.

An attacker could use this information to identify security software that may detect suspicious activity. Examples include auditd, Wazuh, Falco, and AppArmor.

However, the absence of a particular program from the output does not prove that the system is unmonitored.

**MITRE ATT&CK:** T1518.001 – Software Discovery: Security Software Discovery

## 21. Installed Software Packages

**Command:**

```bash
dpkg-query -W > /tmp/enumeration/21_packages.txt 2>&1
```

**Output File:** `21_packages.txt`

**Screenshot:**

<img width="1032" height="890" alt="image" src="https://github.com/user-attachments/assets/a69a7850-24b8-461c-8e31-3724d26180a2" />

**Attacker Analysis:**

The `dpkg-query` command lists installed software packages and their versions on Debian-based systems.

An attacker could examine this information to identify applications with known vulnerabilities or programs that might be useful for further enumeration.

Software version information can also help determine whether a system is missing security updates.

**MITRE ATT&CK:** T1518 – Software Discovery

## 22. Kernel Version and Build Information

**Command:**

```bash
{ uname -r; uname -v; cat /proc/version; } > /tmp/enumeration/22_kernel.txt 2>&1
```

**Output File:** `22_kernel.txt`

**Screenshot:**

<img width="1576" height="449" alt="image" src="https://github.com/user-attachments/assets/e24c47ac-8940-49d9-81bc-189a6e5f9f1b" />

**Attacker Analysis:**

These commands identify the Linux kernel version and build information.

An attacker could compare this information against known vulnerabilities affecting specific kernel versions.

Because ws-15 is a container, the kernel information generally represents the underlying host kernel rather than a separate kernel installed inside the container.

**MITRE ATT&CK:** T1082 – System Information Discovery

## 23. Mounted Filesystems and Disk Space

**Command:**

```bash
{ findmnt; df -h; mount; } > /tmp/enumeration/23_filesystems.txt 2>&1
```

**Output File:** `23_filesystems.txt`

**Screenshot:**

<img width="1588" height="889" alt="image" src="https://github.com/user-attachments/assets/f99ec1a7-1f3e-43fc-9b6d-69da8cef14fb" />

**Attacker Analysis:**

These commands identify mounted filesystems, storage devices, mount points, and available disk space.

An attacker could use this information to discover additional storage locations, shared directories, and writable filesystems.

Mount options can also reveal security restrictions, such as filesystems configured with `noexec` or `nosuid`.

**MITRE ATT&CK:** T1083 – File and Directory Discovery

## 24. SSH Configuration and Permissions

**Command:**

```bash
{ ls -la ~/.ssh /etc/ssh; grep -E '^(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|AuthorizedKeysFile)' /etc/ssh/sshd_config; } > /tmp/enumeration/24_ssh.txt 2>&1
```

**Output File:** `24_ssh.txt`

**Screenshot:**

<img width="1572" height="712" alt="image" src="https://github.com/user-attachments/assets/5be0da25-a166-46bd-aa16-d5c624b73122" />

**Attacker Analysis:**

These commands examine SSH directories and authentication-related configuration settings.

An attacker could use this information to determine whether password authentication or public-key authentication is enabled and whether root login is permitted.

The directory listings can also reveal whether SSH files have insecure permissions.

This enumeration does not require displaying private SSH key contents.

**MITRE ATT&CK:** T1083 – File and Directory Discovery

## 25. Password File Permissions

**Command:**

```bash
{ ls -l /etc/passwd /etc/shadow /etc/gshadow; test -r /etc/shadow && echo "shadow readable" || echo "shadow not readable"; } > /tmp/enumeration/25_password_store.txt 2>&1
```

**Output File:** `25_password_store.txt`

**Screenshot:**

<img width="1564" height="474" alt="image" src="https://github.com/user-attachments/assets/1a64f4f9-24cf-4842-b736-41afa8b909ab" />

**Attacker Analysis:**

This command examines the ownership and permissions of Linux account databases.

The `/etc/passwd` file contains account information, while `/etc/shadow` normally stores password hashes and is protected from standard users.

An attacker could use this information to determine whether sensitive authentication files are improperly accessible.

The command checks permissions without displaying password hashes.

**MITRE ATT&CK:** T1003.008 – OS Credential Dumping: /etc/passwd and /etc/shadow

## 26. Authentication Events and Failed Logins

**Command:**

```bash
sudo bash -c '{ tail -n 50 /var/log/auth.log; lastb -n 20; } > /tmp/enumeration/26_authentication.txt 2>&1'
```

**Output File:** `26_authentication.txt`

**Screenshot:**

<img width="1573" height="889" alt="image" src="https://github.com/user-attachments/assets/ca20e220-721a-4d0c-b6f3-b2ed381bf0e6" />

**Attacker Analysis:**

These commands attempt to retrieve authentication logs and failed login records.

An attacker could use the information to identify active usernames, login timestamps, and remote connection sources.

The results may also reveal patterns in administrative activity.

Because `bthomas` is a standard user, access to some/most authentication logs may be restricted.

**MITRE ATT&CK:** T1033 – System Owner/User Discovery

## 27. Containers and Runtime Permissions

**Command:**

```bash
sudo bash -c '{ docker ps; podman ps; ls -l /var/run/docker.sock /run/containerd/containerd.sock; } > /tmp/enumeration/27_containers.txt 2>&1'
```

**Output File:** `27_containers.txt`

**Screenshot:**

<img width="1585" height="336" alt="image" src="https://github.com/user-attachments/assets/466b1324-bdb8-4ac9-bb29-db0be88450ed" />

**Attacker Analysis:**

These commands attempt to identify container runtimes, running containers, and permissions on common container management sockets.

An attacker could examine whether the current account has access to a container runtime.

Improperly restricted access to container management interfaces can potentially provide elevated privileges or access to additional containers.

Root access was needed to properly run the command. "Sudo snap install docker" was the command used to install docker, as it was not present when running the command initially.

**MITRE ATT&CK:** T1613 – Container and Resource Discovery

## 28. SELinux and AppArmor Status

**Command:**

```bash
sudo bash -c '{ getenforce; aa-status; cat /sys/module/apparmor/parameters/enabled; } > /tmp/enumeration/28_mac_status.txt 2>&1'
```

**Output File:** `28_mac_status.txt`

**Screenshot:**

<img width="1522" height="890" alt="image" src="https://github.com/user-attachments/assets/927105eb-7fe5-4d49-93f7-5712ffa3bfbe" />

**Attacker Analysis:**

These commands attempt to identify mandatory access control protections.

SELinux and AppArmor can restrict what processes are permitted to access, even when normal filesystem permissions would otherwise allow an operation.

An attacker could use this information to understand the security restrictions applied to the environment.

Some commands may not be installed or may be inaccessible inside the system, the commands used in this instance of enumeration needed root access permissions. 

**MITRE ATT&CK:** T1082 – System Information Discovery

## 29. NFS and Network Shares

**Command:**

```bash
sudo bash -c '{ exportfs -v; cat /etc/exports; findmnt -t nfs,nfs4,cifs; } > /tmp/enumeration/29_shares.txt 2>&1'
```

**Output File:** `29_shares.txt`

**Screenshot:**

<img width="1427" height="541" alt="image" src="https://github.com/user-attachments/assets/f58e5cc1-ba2e-4c66-9e24-1f6e2cf9ed54" />

**Attacker Analysis:**

These commands identify NFS exports and mounted network filesystems.

An attacker could use this information to discover shared directories and resources accessible from other systems.

Network shares may contain sensitive files or provide information about relationships between hosts. 

"sudo apt install nfs-kernel-server nfs-common" was used to install the exportfs command used in this enumeration attempt, root access was needed.

For this example, it is a freshly installed instance of NFS, meaning there is not much to view in the file/screenshot output. 

**MITRE ATT&CK:** T1135 – Network Share Discovery

## 30. Hostname and Domain Information

**Command:**

```bash
{ hostname; hostname -f; dnsdomainname; realm list; } > /tmp/enumeration/30_domain.txt 2>&1
```

**Output File:** `30_domain.txt`

**Screenshot:**

<img width="1262" height="355" alt="image" src="https://github.com/user-attachments/assets/b48adfc2-bee6-4194-a2f4-68aae39a9f6b" />

**Attacker Analysis:**

These commands identify the hostname, fully qualified domain name, DNS domain, and possible directory-service membership.

An attacker could use this information to understand the system's identity within the network.

Domain membership information may also indicate whether the system is connected to centralized authentication services.

In this instance, there was no realms the system was connected to, "sudo apt install realmd" was used to install and enable the realmd realm domain features.

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 31. World-Writable Files and Directories

**Command:**

```bash
find /etc /usr/local /opt /var -xdev -perm -0002 -print > /tmp/enumeration/31_world_writable.txt 2>&1
```

**Output File:** `31_world_writable.txt`

<img width="1502" height="895" alt="image" src="https://github.com/user-attachments/assets/21646e37-248e-431f-b28d-6594f26fbcd8" />

**Attacker Analysis:**

This command searches selected system directories for files and directories that are writable by any user.

An attacker could examine these locations for insecure permissions.

World-writable files are especially concerning when they are used by privileged applications or scheduled tasks because unauthorized modifications may affect how those programs operate.

**MITRE ATT&CK:** T1083 – File and Directory Discovery

## 32. Open Files and Deleted Files

**Command:**

```bash
{ lsof -nP; lsof +L1; } > /tmp/enumeration/32_open_files.txt 2>&1
```

**Output File:** `32_open_files.txt`

**Screenshot:**

<img width="1583" height="910" alt="image" src="https://github.com/user-attachments/assets/99a51dec-02ab-46fe-b10f-6a2bef2a65f3" />

**Attacker Analysis:**

The `lsof` command identifies files and network resources opened by running processes.

The `+L1` option identifies open files with a link count below one, including deleted files that remain open.

An attacker could use this information to understand application activity and identify potentially sensitive resources.

Some information may be unavailable without elevated privileges.

**MITRE ATT&CK:** T1083 – File and Directory Discovery

# Part 2: Five Additional Linux Enumeration Commands

The following five commands provide additional enumeration capabilities using standard Linux utilities.

## Additional Command 1: lsblk

**Command:**

```bash
lsblk -f > /tmp/enumeration/extra_01_lsblk.txt 2>&1
```

**Output File:** `extra_01_lsblk.txt`

**Screenshot:**

<img width="922" height="800" alt="image" src="https://github.com/user-attachments/assets/4daf6427-0a68-4934-bbe4-5f24cba3e91d" />

**Information Gathered:**

The `lsblk -f` command displays block devices, filesystem types, filesystem UUIDs, and mount points.

**Attacker Significance:**

An attacker could use this information to identify attached storage devices, additional partitions, and mounted volumes that may contain valuable information.

**MITRE ATT&CK:** T1082 – System Information Discovery

## Additional Command 2: lsmod

**Command:**

```bash
lsmod > /tmp/enumeration/extra_02_lsmod.txt 2>&1
```

**Output File:** `extra_02_lsmod.txt`

**Screenshot:**

<img width="1048" height="896" alt="image" src="https://github.com/user-attachments/assets/82651df9-e484-4e1b-9f79-00af67dd8748" />

**Information Gathered:**

The `lsmod` command displays loaded Linux kernel modules and their usage counts.

**Attacker Significance:**

An attacker could examine the loaded modules to identify kernel functionality, virtualization support, and security-related components.

This information may also help identify features available on the system.

**MITRE ATT&CK:** T1082 – System Information Discovery

## Additional Command 3: sysctl

**Command:**

```bash
sysctl -a > /tmp/enumeration/extra_03_sysctl.txt 2>&1
```

**Output File:** `extra_03_sysctl.txt`

**Screenshot:**

<img width="839" height="883" alt="image" src="https://github.com/user-attachments/assets/99e6ff5c-0ab2-46ec-b956-1f9ef2d74b53" />

**Information Gathered:**

The `sysctl -a` command displays kernel parameters and system configuration settings.

**Attacker Significance:**

An attacker could examine these values to identify security restrictions, networking behavior, and kernel settings relevant to potential exploitation.

**MITRE ATT&CK:** T1082 – System Information Discovery

## Additional Command 4: loginctl

**Command:**

```bash
loginctl list-sessions > /tmp/enumeration/extra_04_loginctl.txt 2>&1
```

**Output File:** `extra_04_loginctl.txt`

**Screenshot:**

<img width="951" height="392" alt="image" src="https://github.com/user-attachments/assets/fa40f879-7fe5-4f98-b4f9-155e5c8a518f" />

**Information Gathered:**

The `loginctl list-sessions` command displays sessions managed by systemd-logind.

**Attacker Significance:**

An attacker could use this information to identify active user sessions and understand which accounts are currently connected.

Because ws-15 is a container, this command may not function if systemd-logind is unavailable.

**MITRE ATT&CK:** T1033 – System Owner/User Discovery

## Additional Command 5: stat

**Command:**

```bash
stat /etc/passwd /etc/shadow /etc/sudoers > /tmp/enumeration/extra_05_stat.txt 2>&1
```

**Output File:** `extra_05_stat.txt`

**Screenshot:**

<img width="1332" height="775" alt="image" src="https://github.com/user-attachments/assets/cca33145-48bc-42c9-b3ca-5c24cd587a4a" />

**Information Gathered:**

The `stat` command displays file permissions, ownership, size, modification timestamps, and inode information.

**Attacker Significance:**

An attacker could examine security-sensitive files to identify unusual permissions or recent modifications.

This information may reveal potential misconfigurations or changes to important system files.

**MITRE ATT&CK:** T1083 – File and Directory Discovery

# Part 3: Bash Enumeration Script

## Creating the Script

The assignment requires a Bash script that automatically executes all 32 enumeration commands and saves their results to separate files.

I prepared a script named `enumerate.sh` that creates `/tmp/enumeration/` and executes the commands.

The script uses output redirection to save both normal output and error messages.

**Script:**

```bash
#!/bin/bash

mkdir -p /tmp/enumeration

run() {
    number="$1"
    name="$2"
    command="$3"

    bash -c "$command" > "/tmp/enumeration/${number}_${name}.txt" 2>&1
}

run 01 identity 'id; groups; sudo -n -l'
run 02 processes 'ps auxww'
run 03 sockets 'ss -tulpen; ss -tunap'
run 04 services 'systemctl list-units --type=service --all --no-pager; service --status-all'
run 05 users 'getent passwd'
run 06 groups 'getent group'
run 07 sudo_members 'getent group sudo; id tcarpenter; id rnovelli; id nkatz'
run 08 network 'ip -br address; ip route; cat /etc/resolv.conf'
run 09 firewall 'ufw status verbose; iptables -S; nft list ruleset'
run 10 neighbors 'ip neigh show'
run 11 smb 'smbstatus; cat /proc/fs/cifs/DebugData'
run 12 system 'uname -a; hostnamectl; cat /etc/os-release'
run 13 sudo_policy 'sudo -n -l'
run 14 sessions 'who; w; last -n 20; lastb -n 20'
run 15 history 'ls -la ~/.bash_history ~/.zsh_history; tail -n 30 ~/.bash_history'
run 16 environment 'env; ps -eo pid,user,comm'
run 17 suid_sgid 'find /usr /bin /sbin /opt -type f \( -perm -4000 -o -perm -2000 \) -print'
run 18 capabilities 'getcap -r /usr /bin /sbin /opt'
run 19 scheduled_tasks 'ls -la /etc/cron*; crontab -l; systemctl list-timers --all --no-pager'
run 20 security_agents 'ps auxww | grep -Ei "auditd|falco|osquery|wazuh|clamd|apparmor|crowdstrike|sentinel|defender"; dpkg -l | grep -Ei "auditd|falco|osquery|wazuh|clamav|apparmor"'
run 21 packages 'dpkg-query -W'
run 22 kernel 'uname -r; uname -v; cat /proc/version'
run 23 filesystems 'findmnt; df -h; mount'
run 24 ssh 'ls -la ~/.ssh /etc/ssh; grep -E "^(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|AuthorizedKeysFile)" /etc/ssh/sshd_config'
run 25 password_store 'ls -l /etc/passwd /etc/shadow /etc/gshadow; test -r /etc/shadow && echo "shadow readable" || echo "shadow not readable"'
run 26 authentication 'tail -n 50 /var/log/auth.log; lastb -n 20'
run 27 containers 'docker ps; podman ps; ls -l /var/run/docker.sock /run/containerd/containerd.sock'
run 28 mac_status 'getenforce; aa-status; cat /sys/module/apparmor/parameters/enabled'
run 29 shares 'exportfs -v; cat /etc/exports; findmnt -t nfs,nfs4,cifs'
run 30 domain 'hostname; hostname -f; dnsdomainname; realm list'
run 31 world_writable 'find /etc /usr/local /opt /var -xdev -perm -0002 -print'
run 32 open_files 'lsof -nP; lsof +L1'

echo "Enumeration completed."
echo "Results saved to /tmp/enumeration/"
```

**Screenshot:**

[INSERT SCREENSHOT – Bash script]

## Executing the Script

**Commands:**

```bash
chmod +x enumerate.sh
./enumerate.sh
```

**Screenshot:**

[INSERT SCREENSHOT – Script execution]

## Verifying the Results

After executing the script, I need to confirm that all 32 numbered output files were created.

**Command:**

```bash
find /tmp/enumeration -maxdepth 1 -type f -name '[0-9][0-9]_*.txt' | wc -l
```

**Expected Result:**

```text
32
```

**Screenshot:**

[INSERT SCREENSHOT – 32 output files]

I can also list the files and their sizes:

```bash
ls -lh /tmp/enumeration/
```

To check for empty files:

```bash
find /tmp/enumeration -maxdepth 1 -type f -name '*.txt' -empty
```

To identify common command errors:

```bash
grep -Ein 'permission denied|command not found|not permitted|cannot access|failed' /tmp/enumeration/*.txt
```

A non-empty file does not necessarily mean the enumeration succeeded. Some commands may produce permission errors or indicate that a utility is not installed.

These errors should be documented rather than treated as successful enumeration results.

# Part 4: Compressing the Enumeration Results

The assignment requires creating archives using TAR, GZIP, ZIP, and 7z.

## Checking the Available Utilities

**Command:**

```bash
which tar gzip zip 7z
```

**Observed Output:**

```text
/usr/bin/tar
/usr/bin/gzip
```

The results confirmed that `tar` and `gzip` were installed.

The `zip` and `7z` commands were not found in the current PATH, so those utilities must be made available before completing the corresponding archive requirements.

**Screenshot:**

[INSERT SCREENSHOT – Available compression utilities]

## Reviewing the Manual Pages

**Commands:**

```bash
man tar
man gzip
man zip
man 7z
```

**Screenshot:**

[INSERT SCREENSHOT – Compression documentation]

## 1. TAR Archive

**Command:**

```bash
tar -cvf enumeration.tar -C /tmp enumeration
```

**Explanation:**

The `tar` command combines the enumeration directory and its contents into a single archive.

The `-c` option creates an archive, `-v` displays the processed files, and `-f` specifies the archive filename.

TAR packages files together but does not compress them by default.

**Screenshot:**

[INSERT SCREENSHOT – TAR archive creation]

**Verification:**

```bash
tar -tf enumeration.tar
```

## 2. GZIP Compression

**Command:**

```bash
gzip -k enumeration.tar
```

**Explanation:**

The `gzip` command compresses the TAR archive into `enumeration.tar.gz`.

The `-k` option preserves the original TAR file.

GZIP compresses a single file, which is why TAR is used first to package the enumeration directory.

**Screenshot:**

[INSERT SCREENSHOT – GZIP compression]

**Verification:**

```bash
gzip -t enumeration.tar.gz
tar -tzf enumeration.tar.gz
```

## 3. ZIP Compression

**Command:**

```bash
zip -r enumeration.zip /tmp/enumeration
```

**Explanation:**

The `zip` command creates a compressed archive containing the enumeration directory and its files.

The `-r` option recursively includes the directory's contents.

The ZIP utility must be installed before this command can be executed successfully.

**Screenshot:**

[INSERT SCREENSHOT – ZIP archive creation]

**Verification:**

```bash
unzip -t enumeration.zip
```

## 4. 7z Compression

**Command:**

```bash
7z a enumeration.7z /tmp/enumeration
```

**Explanation:**

The `7z` command creates a 7-Zip archive containing the enumeration files.

The `a` option adds files and directories to the archive.

The 7z utility must be installed before this command can be executed successfully.

**Screenshot:**

[INSERT SCREENSHOT – 7z archive creation]

**Verification:**

```bash
7z t enumeration.7z
```

## Verifying All Archives

**Command:**

```bash
ls -lh enumeration.tar enumeration.tar.gz enumeration.zip enumeration.7z
```

**Screenshot:**

[INSERT SCREENSHOT – All four archives]

The archive verification commands should be executed to confirm that the archives were created successfully and that their contents can be read.

# Conclusion

This lab demonstrates how native Linux utilities can be used to collect information about a system without relying on specialized enumeration tools.

The initial investigation confirmed that ws-15 was running Ubuntu 22.04.5 LTS and that the standard user `bthomas` had UID `1004` and belonged to the `lab` group.

The sudo configuration also revealed a restricted passwordless permission involving the `find` utility. This demonstrates why sudo policies are important to examine when investigating possible privilege escalation opportunities.

The 32 enumeration commands cover user accounts, running processes, network configuration, services, filesystem permissions, installed software, authentication information, and system security settings.

Each command saves its output into a separate file under `/tmp/enumeration/`, allowing the collected information to be reviewed and documented.

The Bash script automates the collection process, while the compression commands demonstrate how the results can be packaged using TAR, GZIP, ZIP, and 7z.

