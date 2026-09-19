# SEC 335 - Week 4 - 09/19/2026

<h1> Task 1: Enumeration </h1>
<h3> Objective: Use LOLBins to enumerate host information. Save the output of each command to a separate file.

Find the native Windows command to run the commands below, some are likely from the LOLBins assignment. Run each command as the champuser account. Redirect output to files in C:\temp\ (create this folder if it doesn’t exist.). Save all the commands to a script (.bat or Powershell, your choice).

</h3>

<h2> Enumeration Command Outputs: </h2>

# 1. Current user, groups, and privileges
whoami /all > "$Out\01-whoami.txt"

# 2. Running processes
tasklist /v > "$Out\02-tasklist.txt"

# 3. Network connections and listening ports
netstat -ano > "$Out\03-netstat.txt"

# 4. Running services
Get-Service | Format-Table -AutoSize | Out-File "$Out\04-services.txt"

# 5. Local user accounts
net user > "$Out\05-users.txt"

# 6. Local groups
net localgroup > "$Out\06-groups.txt"

# 7. Administrators group members
net localgroup Administrators > "$Out\07-admins.txt"

# 8. Network configuration
ipconfig /all > "$Out\08-ipconfig.txt"

# 9. Firewall configuration
netsh advfirewall show allprofiles > "$Out\09-firewall.txt"

# 10. ARP table
arp -a > "$Out\10-arp.txt"

# 11. SMB sessions
net session > "$Out\11-smb-sessions.txt" 2>&1

# 12. System information
systeminfo > "$Out\12-systeminfo.txt"
