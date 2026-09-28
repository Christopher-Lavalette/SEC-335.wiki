# SEC 335 - Week 5 - 09/27/2026

<h1> Task 1: Macro Creation and Delivery </h1>
<h3> Objective: Create a malicious macro in Microsoft Word that downloads and executes a payload, demonstrating the technique threat actors use in phishing campaigns.
</h3>

<h1> Task 1: Videos </h1>

All of the Requirements for Task 4 have been bundled into the one video listed below.

*************************************************************************************************************************************************


<p align="center"> <a href="https://www.youtube.com/watch?v=-oSlfxLWAas"> <img src="https://img.youtube.com/vi/-oSlfxLWAas/maxresdefault.jpg" alt="Watch SEC-335 Microsoft Word Macro Creation and Delivery" width="800" /> </a> </p> <p align="center"> <strong> This is the full video for Task #1 each required aspect for the video is broken off into separate videos as asked below: </strong> </p>



<div align="center">

[Link to FULL Video](https://www.youtube.com/watch?v=-oSlfxLWAas)

Tech Journal Submission - Submit the following: 

[(1) a video showing the VBA editor with your macro code being pasted](https://youtu.be/juWvIXcZPDU)

[(2) a video of the macro executing and the download occurring](https://www.youtube.com/watch?v=T5q1K3aFFFU)

[(3) a video of the Meterpreter session being established in Metasploit](https://www.youtube.com/watch?v=iHGIKGb7NZQ)

</div>


*************************************************************************************************************************************************

## How This Macro Achieves Code Execution

The macro uses the `AutoOpen` VBA procedure to execute automatically when the Word document is opened and macros are enabled. It first creates an HTTP connection to the attack VM and downloads the Meterpreter payload from the specified URL. The macro then uses `ADODB.Stream` to save the downloaded executable as `launcher.exe` in the user's Documents folder. After confirming that the file exists, `WScript.Shell` executes the downloaded program. The Meterpreter payload then establishes a reverse connection back to the Metasploit handler, giving the attacker a Meterpreter session on the Windows system.

The process can be summarized as:

```text
Word document opened
        V
AutoOpen macro executes
        V
Downloads (windows-payload.exe) RAT over HTTP
        V
Saves payload as launcher.exe
        V
Executes launcher.exe
        V
Payload connects to Metasploit
        V
Meterpreter session established
```

## MITRE ATT&CK Technique ID(s)

* **T1059.005 — Command and Scripting Interpreter: Visual Basic**

The attack uses VBA to execute commands and perform the download and execution.


<h1> Task 1: Questions to Answer </h1>

## Why is the "AutoOpen" macro name significant?

`AutoOpen` is significant because it is a special Word VBA procedure that executes automatically when the document is opened, provided that macros are allowed to run. This means the user does not have to manually open the VBA editor or select the macro. In this lab, `AutoOpen` causes the payload download and execution process to begin when the document is opened, allowing the microsoft-payload.exe/launcher.exe RAT to download from the Kali VM and be ran on the Windows VM.

## What defensive measures can organizations implement to block macro-based attacks?

Organizations can disable VBA macros by default, especially for documents received from the Internet or email. Microsoft Office policies can also require macros to be digitally signed or explicitly approved before they can execute. Email security systems can scan or block suspicious macro-enabled attachments, while endpoint security software can detect Office applications making unusual network connections or launching executables. Application allow listing can further restrict which programs are permitted to execute.


<h1> Task 2:  Backdoor an Executable (PuTTY) </h1>
<h3> Objective: Add a backdoor to a legitimate Windows program that you’d use on a day-to-day basis , demonstrating how supply chain attacks and trojanized software can be used to maintain covert access.
</h3>

<h1> Task 2: Video </h1>

*************************************************************************************************************************************************


<p align="center"> <a href="https://www.youtube.com/watch?v=Z5lQKII3mPc"> <img src="https://img.youtube.com/vi/Z5lQKII3mPc/maxresdefault.jpg" alt="Watch SEC-335 Microsoft Word Macro Creation and Delivery" width="800" /> </a> </p> <p align="center"> <strong> This is the full video for Task #2 </strong> </p>

<div align="center">

[Link to Video](https://www.youtube.com/watch?v=Z5lQKII3mPc)

</div>


*************************************************************************************************************************************************

### How does this technique achieve persistence and evasion?

A backdoored executable combines the functionality of a legitimate program with an additional payload. When the user launches the modified application, the legitimate application can continue to operate while the embedded payload establishes a connection to the attacker's system. This can make malicious activity less obvious because the user sees a program they expect to run. In this lab, the modified executable demonstrates how software that appears legitimate can also execute unauthorized code.

### MITRE ATT&CK IDs

```text
T1195.002 — Supply Chain Compromise: Compromise Software Supply Chain
T1036 — Masquerading
T1055 — Process Injection
```

For this particular lab, with how the payload was embedded and downloaded, the most directly relevant concepts are **T1195.002** when discussing a compromised software distribution and **T1036** when the modified executable is presented as legitimate software.


<h1> Task 2: Questions to Answer </h1>

### Question: Why is it difficult for antivirus software to detect backdoored executables?

Backdoored executables can be difficult to detect when the malicious modification is designed to preserve the original program's functionality and does not match a known malware signature. This is especially concerning when an executable like PuTTY because it is often used by Admins to control important systems remotely. An attacker could very easily use this method to therefore capture passwords and escalate rapidly, as linked below. Modern endpoint security can nevertheless detect many such files using behavioral analysis, reputation systems, code-signing validation, static analysis, and other techniques. Detection therefore depends on the specific modification and the security controls in place.

[Real world example where this happened](https://www.bleepingcomputer.com/news/security/ransomware-gang-targets-windows-admins-via-putty-winscp-malvertising/)

### Question: How could an attacker distribute a backdoored executable at scale?

An attacker could distribute a compromised application through a compromised software distribution channel, malicious third-party download site, compromised update mechanism, phishing campaign, or another location where users expect to obtain legitimate software. A genuine-looking application can increase the likelihood that users will execute it.

### Question: What is the risk of using unsigned or unverified software from third-party sources?

Unsigned or unverified software makes it more difficult for users and organizations to establish who produced the software and whether it has been modified. A legitimate digital signature and trusted distribution source provide additional integrity and authenticity information. Organizations can reduce this risk by using trusted software repositories, verifying digital signatures, maintaining application allow lists, and monitoring software installations. This becomes exceptionally hard to do however, when low level users can download their own software, often bypassing these checks. 

<h1> Task 3: Credential-Based Lateral Movement with PSExec  </h1>
<h3> Objective: Use stolen credentials with Metasploit's PSExec module to gain remote access to the target system and enumerate it using Meterpreter.
</h3>

<h1> Task 3: Video </h1>

*************************************************************************************************************************************************


<p align="center"> <a href="https://www.youtube.com/watch?v=6b4y0jSd5r8"> <img src="https://img.youtube.com/vi/v=6b4y0jSd5r8/maxresdefault.jpg" alt="Watch SEC-335 Microsoft Word Macro Creation and Delivery" width="800" /> </a> </p> <p align="center"> <strong> This is the full video for Task #2 </strong> </p>

<div align="center">

[Link to Video](https://www.youtube.com/watch?v=6b4y0jSd5r8)

</div>


*************************************************************************************************************************************************
