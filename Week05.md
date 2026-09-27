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

Organizations can disable VBA macros by default, especially for documents received from the Internet or email. Microsoft Office policies can also require macros to be digitally signed or explicitly approved before they can execute. Email security systems can scan or block suspicious macro-enabled attachments, while endpoint security software can detect Office applications making unusual network connections or launching executables. Application allow listing can further restrict which programs are permitted to execute. Windows Security as well as Windows Defender Firewall both blocked the file from being downloaded when I ran the macro, so better pre-configured network-wide policies. 


<h1> Task 2:  Backdoor an Executable (PuTTY) </h1>
<h3> Add a backdoor to a legitimate Windows program that you’d use on a day-to-day basis , demonstrating how supply chain attacks and trojanized software can be used to maintain covert access.
</h3>

<h1> Task 1: Video </h1>

*************************************************************************************************************************************************


<p align="center"> <a href="https://www.youtube.com/watch?v=Z5lQKII3mPc"> <img src="https://img.youtube.com/vi/Z5lQKII3mPc/maxresdefault.jpg" alt="Watch SEC-335 Microsoft Word Macro Creation and Delivery" width="800" /> </a> </p> <p align="center"> <strong> This is the full video for Task #2 </strong> </p>

<div align="center">

[Link to Video](https://www.youtube.com/watch?v=Z5lQKII3mPc)

</div>


*************************************************************************************************************************************************

