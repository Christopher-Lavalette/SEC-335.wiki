# SEC-335 Lab Report

## Part 1 – EasyTier Service Configuration and Peer Connectivity

The first part of the lab focused on obtaining and configuring the EasyTier service file. The `christopher-lavalette-easyteir.service` file was obtained and moved into the appropriate system directory so that the service could be used in the intended environment.

Configuring the service file in the correct location is important because system services rely on properly placed configuration files to start and operate as expected. This step establishes the underlying connectivity environment needed for the remaining lab activities.

The screenshot below documents the Part 1 requirements and the process of obtaining the EasyTier service file and moving it to the correct path.

![Part 1 requirements and EasyTier service configuration](https://github.com/user-attachments/assets/6ca783ab-fbd0-488b-b474-e05df3afd0e8)

After configuring the service, the EasyTier command-line interface was used to verify peer connectivity. The output shows two EasyTier peers, demonstrating that the expected peer connections were present.

Establishing and verifying these peer connections is important because it confirms that the networking component was configured before proceeding with the subsequent lab tasks.

![EasyTier CLI peers](https://github.com/user-attachments/assets/ae56cfc4-3675-47a4-889f-48c762b9464d)

## Part 2 – Backdoor Creation and Delivery Demonstration

The second part of the lab involved creating a file named `backdoor` and demonstrating a simulated malware delivery scenario. The objective was to illustrate how a file hosted on a remote HTTP server could be downloaded onto another system under a different filename.

The screenshot below shows the creation of the `backdoor` file.

![Backdoor file creation](https://github.com/user-attachments/assets/a255a170-6841-4c2b-9c4e-6f13cf56e03b)

### Download Script

A script named `download.sh` was used to demonstrate the file download process. The script was designed to retrieve the remotely hosted file and save it locally under the name `report`.

The screenshot below shows the `download.sh` script.

![Download script](https://github.com/user-attachments/assets/a3687d24-1578-4316-9e8d-99d89dc2b937)

The script's purpose was to demonstrate several stages of a file delivery process:

- **Download:** Retrieve the remotely hosted file through an HTTP request.
- **File naming:** Save the downloaded file as `report`.
- **Download verification:** Check whether the download operation completed successfully.
- **Execution permissions:** Demonstrate the permission changes associated with making a downloaded file executable.
- **Execution attempt:** Illustrate the transition from downloading a file to attempting to run it.

This scenario demonstrates why downloading files from untrusted sources can introduce security risks. A file presented under an ordinary name, such as `report`, may not necessarily be a legitimate document or application.

### Download Results

The screenshot below documents the successful execution of the download script and the retrieval of the `backdoor` file from the C2 system's HTTP server.

The file was saved locally as `report`. The resulting Meterpreter session demonstrates that the downloaded file executed and established the expected connection in the lab environment.

![Successful download and Meterpreter session](https://github.com/user-attachments/assets/d785f0b1-9e4e-4a27-8901-bb85bb9c501b)

The next screenshot provides additional evidence of the resulting access. The Meterpreter session identifies the connected container using the hostname `ws-15`.

This is significant because it provides an additional point of verification beyond the download itself. The presence of the session and the displayed hostname demonstrate that the lab environment reached the expected connected state.

![Meterpreter session showing ws-15 hostname](https://github.com/user-attachments/assets/4144d4e6-8ab4-4c7e-96fe-106015ba827d)

## Part 3 – Meterpreter Enumeration and Operating System Compatibility

The third part of the lab examined the behavior of Meterpreter enumeration modules when used against a Linux target.

Enumeration is an important component of security testing because it involves gathering information about a system after access has been established. Depending on the operating system, this information can include running services, installed applications, logged-on users, network shares, system updates, and domain information.

For this portion of the lab, six Windows-specific Meterpreter enumeration modules were tested. The purpose was to determine whether these modules could successfully retrieve information from the Linux container.

The screenshot below documents the six enumeration commands that were executed during testing.

![Meterpreter enumeration commands](https://github.com/user-attachments/assets/dc867d6f-95d1-4d4e-9e3f-e0d83de23c19)

### Meterpreter Enumeration Comparison

| Meterpreter command | Worked on Linux? (Y/N) | Notes |
|---|---|---|
| `post/windows/gather/enum_shares` | N | Windows-specific module. Reported no network shares, then failed because Linux Meterpreter does not support the required Windows SID functionality. |
| `post/windows/gather/enum_patches` | N | Windows-specific module. Failed because the Linux session does not support the Windows ExtAPI WMI queries required to enumerate installed patches. |
| `post/windows/gather/enum_services` | N | Windows-specific module. Searched for Windows services but found zero matching services on the Linux target. |
| `post/windows/gather/enum_logged_on_users` | N | Windows-specific module. The session lacked the Windows registry and Railgun features required for this enumeration. |
| `post/windows/gather/enum_applications` | N | Windows-specific module. Attempted to enumerate installed applications using Windows-specific functionality and returned an empty application list. |
| `post/windows/gather/enum_computers` | N | Windows-specific module. Failed because the Linux target was not part of a Windows domain, so the module could not retrieve a domain name. |

### Explanation of Results

The results demonstrate that the six Windows enumeration modules were incompatible with the Linux Meterpreter session.

Although Meterpreter is available for multiple operating systems, its capabilities depend on the platform on which the session is running. Windows and Linux expose different system interfaces, administrative features, and methods of retrieving system information.

For example, several of the tested Windows modules rely on functionality such as:

- **Windows Registry:** Used to retrieve configuration information and other system details.
- **Windows Management Instrumentation (WMI):** Used to query system information, including installed software and updates.
- **Railgun:** Provides access to Windows API functionality through Meterpreter.
- **Windows Security Identifiers (SIDs):** Used to identify Windows accounts and security principals.
- **Windows Domain Information:** Used to retrieve information about domain membership and network environments.

These capabilities are not available in the same form on a Linux Meterpreter session. As a result, modules designed specifically for Windows cannot be expected to function correctly against Linux systems.

The testing also highlights an important distinction between having an active Meterpreter session and having access to every enumeration capability. Establishing a session does not automatically mean that all post-exploitation modules are supported.

### Key Takeaways

The enumeration results reinforce several important concepts:

- Enumeration modules must be selected based on the target operating system.
- A successful Meterpreter connection does not guarantee compatibility with every post-exploitation module.
- Windows-specific functionality cannot be assumed to exist on Linux.
- Failed enumeration attempts can provide useful information about the target environment and the limitations of the tools being used.

Overall, this portion of the lab demonstrated the importance of understanding operating system compatibility when selecting security testing tools and interpreting their results.

## Part 4 – SSH Connectivity

The fourth part of the lab involved establishing an SSH connection to the container using the Metasploit `ssh_login` module.

SSH, or Secure Shell, is a protocol used to establish encrypted remote connections to systems. It is commonly used by administrators to manage Linux servers and other networked devices.

The screenshot below shows the successful connection to the container using the `ssh_login` Metasploit module.

![Successful SSH connection](https://github.com/user-attachments/assets/67de0bc9-8372-4c8c-b133-fe8fec15fa1b)

The successful connection demonstrates that SSH access was available and that the module was able to establish a session with the target system.

This portion of the lab also illustrates the importance of understanding different methods of remote access. While the earlier activities demonstrated a Meterpreter session, SSH provides another method of interacting with a remote Linux system.

The two methods serve different purposes and rely on different protocols and authentication mechanisms.

## Part 5 – Cleanup and Environment Reset

The final part of the lab focused on cleaning up the environment and returning the container to its original state.

Cleanup is an important step in security testing because changes made during an assessment should not unnecessarily persist after testing has concluded. This includes removing test files, reverting modifications, and ensuring that the environment is no longer left in the altered state used during the exercise.

The screenshot below documents the cleanup process and the resulting container state.

![Container cleanup and reset](https://github.com/user-attachments/assets/351171eb-66a4-455c-b229-df768f9dff6e)

The screenshot, along with the cleanup portion of the Part 3 video, demonstrates that the container was fully reset. Any backdoored files were reverted, along with the other requested changes.

Completing this step ensured that the lab environment was returned to a clean state rather than being left with the modifications introduced during testing.

## Video Demonstration

The video below provides the full demonstration associated with Part 3 of the lab.

[![Watch SEC-335 Microsoft Word Macro Creation and Delivery](https://img.youtube.com/vi/g2VkU_eDNSE/maxresdefault.jpg)](https://www.youtube.com/watch?v=g2VkU_eDNSE)

[Watch the full video on YouTube](https://www.youtube.com/watch?v=g2VkU_eDNSE)

## Overall Lab Conclusion

This lab demonstrated several important concepts related to system configuration, network connectivity, file delivery, remote access, enumeration, and environment cleanup.

The initial EasyTier configuration established the networking environment and verified peer connectivity. The subsequent file delivery demonstration illustrated how a remotely hosted file could be transferred to a target container and how its execution could result in a remote session.

The enumeration portion highlighted the importance of operating system compatibility when selecting post-exploitation modules. Specifically, the testing demonstrated that Windows-specific enumeration modules do not necessarily function within a Linux Meterpreter session, even when a connection has already been established.

The SSH portion provided an additional example of remote access through a different protocol, while the final cleanup step demonstrated the importance of restoring the environment after completing security testing.

Taken together, these activities reinforced the importance of understanding the target operating system, selecting appropriate tools, verifying results, and properly cleaning up after a security assessment.