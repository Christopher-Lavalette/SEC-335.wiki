# SEC 335 - Week 4 - 09/19/2026

<h1> Task 1: Enumeration </h1>
<h3> Objective: Use LOLBins to enumerate host information. Save the output of each command to a separate file.

Find the native Windows command to run the commands below, some are likely from the LOLBins assignment. Run each command as the champuser account. Redirect output to files in C:\temp\ (create this folder if it doesn’t exist.). Save all the commands to a script (.bat or Powershell, your choice).

</h3>

<h2> Enumeration Command Outputs: </h2>
Each is command is listed below as was in the enumeration powershell script, containing their write path as well.


<h3> 1. Current user, groups, and privileges </h3>

``` cmd
whoami /all > "$Out\01-whoami.txt" 

```

<h3> 2. Running processes </h3>

``` cmd
tasklist /v > "$Out\02-tasklist.txt"
```

<h3> 3. Network connections and listening ports </h3>

``` cmd
netstat -ano > "$Out\03-netstat.txt"
```

<h3> 4. Running services </h3>

``` cmd
Get-Service | Format-Table -AutoSize | Out-File "$Out\04-services.txt"
```

<h3> 5. Local user accounts </h3>

``` cmd
net user > "$Out\05-users.txt"
```

<h3> 6. Local groups </h3>

``` cmd
net localgroup > "$Out\06-groups.txt"
```

<h3> 7. Administrators group members </h3>

``` cmd
net localgroup Administrators > "$Out\07-admins.txt"
```

<h3> 8. Network configuration </h3>

``` cmd
ipconfig /all > "$Out\08-ipconfig.txt"
```

<h3> 9. Firewall configuration </h3>

``` cmd
netsh advfirewall show allprofiles > "$Out\09-firewall.txt"
```

<h3> 10. ARP table </h3>

``` cmd
arp -a > "$Out\10-arp.txt"
```

<h3> 11. SMB sessions </h3>

``` cmd
net session > "$Out\11-smb-sessions.txt" 2>&1
```

<h3> 12. System information </h3>

``` cmd
systeminfo > "$Out\12-systeminfo.txt"
```
