## Task 1 Prerequisite
<img width="1117" height="936" alt="image" src="https://github.com/user-attachments/assets/dadcc58e-5ac5-430e-a395-69933e7efaba" />

<img width="701" height="1110" alt="image" src="https://github.com/user-attachments/assets/a2f77fc8-e7b2-43d1-99b0-0f64424af134" />

## Task 2 Prerequisite
<img width="1036" height="920" alt="image" src="https://github.com/user-attachments/assets/49747317-722d-40ad-87d0-6f13b70344b5" />
The PAC (Privilege Attribute Certificate) contains the user's identity information, including their RID, group memberships, and ticket validity, and is digitally signed by the KDC using the krbtgt key.

## Task 3 Initial Access RAT 

<img width="1248" height="292" alt="image" src="https://github.com/user-attachments/assets/721fd5a9-62b6-434a-bbeb-d75e60e23c95" />
Creating the update.exe RAT.

<img width="1197" height="211" alt="image" src="https://github.com/user-attachments/assets/d45e7a0c-a3e6-41bb-ad47-e28e9ffd8c26" />
Using SMB to share update.exe to the Windows workstation

<img width="1411" height="763" alt="image" src="https://github.com/user-attachments/assets/c0caab99-ae5e-4ae9-b5c1-dd811933ac95" />
Update.exe on the Windows workstation

<img width="1668" height="989" alt="image" src="https://github.com/user-attachments/assets/72bc8e2a-1c34-4762-ab2d-2531aa1391a9" />
Successful RAT-ed connection from the Kali VM to the Windows workstation.

## Task 4 Recon From the Metasploit Foothold

<img width="1856" height="699" alt="image" src="https://github.com/user-attachments/assets/14d0356b-3f3a-48fe-831d-0fe2a728c09d" />
Screenshot showing the SVC_backup inside the domain admin group, whoami, nltest, and net group commands. 

<img width="1765" height="868" alt="image" src="https://github.com/user-attachments/assets/81bfae6e-a937-4b93-b0e8-1f59ecaa8d4b" />
The given command did not work without a Windows Active Directory Module, so a backup command was to use Window's built-in setspn utility.

```bash

setspn -T ws08.local -Q */*

```

<img width="1252" height="1054" alt="image" src="https://github.com/user-attachments/assets/a1d4b4d9-f0c7-4189-8630-91097d7a43e2" />

This screenshot shows the three SPN registrations.

``` bash
svc_sql
svc_iis
svc_backup
```

### What This Is Worth to an Attacker:

The reconnaissance revealed a significant misconfiguration in the Active Directory environment. The svc_backup account is a member of the Domain Admins group, giving it extensive privileges across the domain. The SPN enumeration also identified three service accounts: svc_sql, associated with the SQL Server service, svc_iis, associated with the intranet web service, and svc_backup, associated with the backup web service. These accounts are potential Kerberoasting targets because their registered SPNs allow authenticated domain users to request service tickets that can be examined through offline password guessing. The svc_backup account is especially concerning because compromising its credentials could provide an attacker with Domain Administrator privileges. This demonstrates how excessive permissions assigned to service accounts can turn an otherwise ordinary service account into a significant security risk.

## Task 5 Kerberoasting
<img width="1138" height="804" alt="image" src="https://github.com/user-attachments/assets/61748aa8-93f0-41db-8a8e-02df19cf888f" />
Rubeus did not appear in the /Tools directory as it should have. Impact was attempted to be used instead, however due to time sync issues between kali and the AD, as well as the seemingly outdated nature of Impact, this task was not able to be completed. 
