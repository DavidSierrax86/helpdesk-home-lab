# Lab Setup

## Goal
Create the virtual machines for the helpdesk lab.

## Virtualization software
Oracle VirtualBox Version 7.2.22

## Virtual machines
| Name | Operating System | RAM | Disk |
|---|---|---|---|
| Server 2022 | Server 2022 | 8 GB | 50 GB |
| Server 2025 | Server 2025 | 8 GB | 50 GB |

## Steps I took
1. Download and install Oracle VirtualBox.
2. Download the ISO file for Windows Server 2022 and Server 2025 from Microsoft.
3. Open Oracle VirtualBox and click "New".
4. Create a virtual machine named Server 2022 with the version as Windows 2022 (64-bit).
5. Create another virtual machine named Server 2025 with the version as Windows 2025 (64-bit).
6. For both VMs click "Settings" and set processors to 2 and base memory to 8192 MB (8 GB).
7. Start Server 2022 VM.
8. The VM fails to boot and asks for an ISO. Select the Server 2022 ISO, then click Mount and Retry Boot.
9. Hit "Next" and then "Install now."
10. Select "Windows Server 2022 Standard Evaluation (Desktop Experience)" and click next.
11. Accept Microsoft Software License Terms then click next again.
12. Select Custom install and click next.
13. Set password for administrator account. 
14. Click input and select "Insert Ctrl+Alt+Del." Then type in the newly created password.
15. Repeat steps 7-14 for the Server 2025 VM making sure to select the Server 2025 ISO file for step 9.
16. Keep in mind that the server 2025 installer is slightly different from Server 2022.

## Problems and fixes
None so far.

## Screenshots
![VM List](screenshots/vm-list-servers.png)
![Server 2022 Settings](screenshots/server-2022-settings.png)
![Server 2025 Settings](screenshots/server-2025-settings.png)
