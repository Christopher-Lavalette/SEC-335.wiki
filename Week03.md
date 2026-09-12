# SEC 335 - Week 3 - 09/12/2026


<h1> Task 1: LOLBin Identification and Documentation </h1>

<h3> Advisory Sources: </h3>

* [ACSC: PRC State-Sponsored Actors Compromise and Maintain Persistent Access to US Critical Infrastructure](https://www.cyber.gov.au/about-us/view-all-content/alerts-and-advisories/prc-state-sponsored-actors-compromise-and-maintain-persistent-access-us-critical-infrastructure)

* [NSA/CISA: Living off the Land - Reducing the Impact of Environment-Framing Techniques](https://media.defense.gov/2023/May/24/2003229517/-1/-1/0/CSA_Living_off_the_Land.PDF)

<h3> MITRE ATT&CK Reference: </h3>

* [T1218 - System Binary Proxy Execution](https://attack.mitre.org/techniques/T1218/)

* [T1059 - Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/)

* [T1105 - Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/)


| Binary                    | Legitimate purpose                               | Abuse method                                                     | MITRE ATT&CK                                                             |
| ------------------------- | ------------------------------------------------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `cmd.exe`                 | Windows command interpreter                      | Execute commands, scripts and other utilities                    | **T1059.003 – Windows Command Shell**                                    |
| `wmic.exe`                | Command-line interface to WMI                    | Query processes/system information and perform WMI operations    | **T1047 – Windows Management Instrumentation**                           |
| `powershell.exe`          | Windows scripting/automation environment         | Execute commands/scripts and perform discovery                   | **T1059.001 – PowerShell**                                               |
| `mshta.exe`               | Execute HTML Application files                   | Proxy execution of script/code through trusted Microsoft binary  | **T1218.005 – Mshta**                                                    |
| `net.exe`                 | Windows network/user/service administration      | Enumerate users, groups, shares, services and domain information | **T1078.002 – Domain Accounts** / context-dependent discovery techniques |
| `ipconfig/arp/route.exe`            | Display network configuration                    | Discover IP addresses, interfaces, DNS configuration/cache       | **T1016 – System Network Configuration Discovery**                       |
| `netstat.exe`             | Display network connections/statistics           | Discover connections, listening ports and routing information    | **T1049 – System Network Connections Discovery**                         |
| `tasklist.exe`            | Display running processes                        | Process/software/service discovery                               | **T1057 – Process Discovery**                                            |
| `whoami.exe`              | Display current user/group/privilege information | Determine account, groups and privileges                         | **T1033 – System Owner/User Discovery**                                  |
| `systeminfo.exe`          | Display Windows system information               | Enumerate OS, hardware and system configuration                  | **T1082 – System Information Discovery**                                 |
| `ntdsutil.exe`            | Manage Active Directory databases                | Obtain/copy `ntds.dit` from domain controllers                   | **T1003.003 – NTDS**                                                     |
| `reg.exe`                 | Manage Windows Registry                          | Export registry hives containing credential information          | **T1552.002 – Credentials in Registry**                                  |
| `vssadmin.exe`            | Manage Volume Shadow Copies                      | Create shadow copies to access locked files such as `NTDS.dit`   | **T1006 – Direct Volume Access**                                         |
| `netsh.exe`               | Configure Windows networking/firewall            | Modify firewall settings or establish port proxying              | **T1562.004 – Disable or Modify System Firewall** / **T1090 – Proxy**    |
| `certutil.exe`            | Certificate-management utility                   | Download/transfer/obfuscate files                                | **T1105 – Ingress Tool Transfer**                                        |
| `ldifde.exe`              | Import/export Active Directory data              | LDAP/domain enumeration and file transfer                        | **T1078.002 – Domain Accounts** / **T1105** depending on behavior        |
| `dsquery.exe`             | Query Active Directory                           | Enumerate domain users/groups/objects                            | **T1018/T1087-related discovery**, depending on query                    |
| `quser.exe` / `query.exe` | Display logged-on sessions                       | Identify active users and sessions                               | **T1033 – System Owner/User Discovery**                                  |
| `netstat.exe`             | Network diagnostics                              | Identify active TCP connections/listening ports                  | **T1049**                                                                |
| `ping.exe`                | Network connectivity test                        | Probe systems for network reachability                           | **T1016/T1046**, depending on use                                        |
