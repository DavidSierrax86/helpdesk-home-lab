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
1. Download Oracle VirtualBox from the internet.
2. Download the ISO file for Windows Server 2022 and Server 2025 from Microsoft.
3. Open Oracle VirtualBox and click "New".
4. Create a virtual machine named Server 2022 with the version as Windows 2022 (64-bit).
6. Create another virtual machine named Server 2025 with the version as Windows 2025 (64-bit).
7. For both VMs click "Settings" and set processors to 2 and base memory to 8192 MB (8 GB).
8. Start Server 2022 VM.
9. VirtualBox will say that the VM failed to boot and will ask for an ISO file to be selected. Select the Server 2022 ISO file then mount and reboot.
10. Hit "Next" and then "Install now."
11. Select "Windows Server 2022 Standard Evaluation (Desktop Experience)" and click next.
12. Accept Microsoft Software License Terms then click next again.
13. Select Custom install and click next.
14. Once Server 2022 installs and reboots, make a password.
15. Click input and select "Insert Ctrl+Alt+Del." Then type in the newly created password.
16. Repeat steps 8-15 for the Server 2025 VM making sure to select the Server 2025 ISO file for step 9

## Problems and fixes
None so far.

## Screenshots
![VM List](screenshots/vm-list-servers.png)
![Server 2022 Settings](screenshots/server-2022-settings.png)
![Server 2025 Settings](screenshots/server-2025-settings.png)
