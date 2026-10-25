# SEC-335: Living Off the Land on Linux – Host Enumeration

**Name:** Christopher Lavalette  
**Course:** SEC-335  
**Assigned Container:** ws-15  
**Operating System:** Ubuntu 22.04.5 LTS  
**Username:** bthomas  
**Date:** October 24, 2026

## Objective

The purpose of this lab is to use native Linux commands to enumerate a system and collect information that could be useful to an attacker.

The assignment involves collecting information about users, permissions, running processes, network connections, installed software, security configurations, and possible privilege escalation opportunities.

Each enumeration command saves its output to a separate text file inside `/tmp/enumeration/`.

The lab also includes researching five additional Linux enumeration commands, writing a Bash script to automate the enumeration process, and compressing the collected results using TAR, GZIP, ZIP, and 7z.

## Lab Environment

I connected to my assigned Ubuntu container through the SEC-335 jump host.

**SSH Command:**

```bash
ssh -p 10015 bthomas@192.168.3.205
```

**Screenshot:**

[INSERT SCREENSHOT – SSH connection]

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

[INSERT SCREENSHOT – Environment verification]

### Creating the Enumeration Directory

**Command:**

```bash
mkdir -p /tmp/enumeration
```

I created `/tmp/enumeration/` to store the output of the 32 enumeration commands.

**Screenshot:**

[INSERT SCREENSHOT – Enumeration directory]

# Part 1: Linux Host Enumeration

## 1. Current User, Groups, and Privileges

**Command:**

```bash
{ id; groups; sudo -n -l; } > /tmp/enumeration/01_identity.txt 2>&1
```

**Output File:** `01_identity.txt`

**Screenshot:**

[INSERT SCREENSHOT 01]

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

[INSERT SCREENSHOT 02]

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

[INSERT SCREENSHOT 03]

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

[INSERT SCREENSHOT 04]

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

[INSERT SCREENSHOT 05]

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

[INSERT SCREENSHOT 06]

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

[INSERT SCREENSHOT 07]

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

[INSERT SCREENSHOT 08]

**Attacker Analysis:**

These commands display network interfaces, assigned IP addresses, routing information, and configured DNS resolvers.

An attacker could use this information to understand the system's network connectivity and determine how the container communicates with other systems.

Routing information may also reveal potential paths to additional network resources.

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 9. Firewall Configuration

**Command:**

```bash
{ ufw status verbose; iptables -S; nft list ruleset; } > /tmp/enumeration/09_firewall.txt 2>&1
```

**Output File:** `09_firewall.txt`

**Screenshot:**

[INSERT SCREENSHOT 09]

**Attacker Analysis:**

These commands attempt to identify firewall rules and network filtering policies.

An attacker could use this information to determine which types of network traffic are permitted or blocked.

Some firewall utilities may require administrative privileges or may not be installed inside the container.

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 10. ARP and Neighbor Table

**Command:**

```bash
ip neigh show > /tmp/enumeration/10_neighbors.txt 2>&1
```

**Output File:** `10_neighbors.txt`

**Screenshot:**

[INSERT SCREENSHOT 10]

**Attacker Analysis:**

The `ip neigh show` command displays neighboring network devices known to the system.

The output may contain IP addresses, MAC addresses, and neighbor connection states.

An attacker could use this information to identify other systems on the local network and better understand the surrounding network environment.

**MITRE ATT&CK:** T1016 – System Network Configuration Discovery

## 11. SMB Sessions

**Command:**

```bash
{ smbstatus; cat /proc/fs/cifs/DebugData; } > /tmp/enumeration/11_smb.txt 2>&1
```

**Output File:** `11_smb.txt`

**Screenshot:**

[INSERT SCREENSHOT 11]

**Attacker Analysis:**

These commands attempt to identify SMB sessions and CIFS network connections.

An attacker could use this information to discover shared network resources and identify connections to other systems.

If SMB is not installed or configured, the commands may return errors or no session information.

**MITRE ATT&CK:** T1049 – System Network Connections Discovery

## 12. System Information

**Command:**

```bash
{ uname -a; hostnamectl; cat /etc/os-release; } > /tmp/enumeration/12_system.txt 2>&1
```

**Output File:** `12_system.txt`

**Screenshot:**

[INSERT SCREENSHOT 12]

**Attacker Analysis:**

These commands identify the operating system, hostname, kernel, and architecture.

The operating system was previously confirmed as Ubuntu 22.04.5 LTS.

An attacker could use this information to research vulnerabilities associated with specific operating system and kernel versions.

**MITRE ATT&CK:** T1082 – System Information Discovery

## 13. Sudo Privileges

**Command:**

```bash
sudo -n -l > /tmp/enumeration/13_sudo_policy.txt 2>&1
```

**Output File:** `13_sudo_policy.txt`

**Screenshot:**

[INSERT SCREENSHOT 13]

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

[INSERT SCREENSHOT 14]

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

[INSERT SCREENSHOT 15]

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

[INSERT SCREENSHOT 16]

**Attacker Analysis:**

The `env` command displays environment variables, while `ps` identifies running processes and their owners.

Environment variables can reveal application configuration, executable search paths, usernames, and potentially sensitive values.

An attacker could use this information to understand how applications are configured and identify possible weaknesses.

**MITRE ATT&CK:** T1082 – System Information Discovery