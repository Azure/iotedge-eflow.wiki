## Table of Contents
1. [What kind of support does Microsoft provide for Azure IoT Edge for Linux on Windows (EFLOW)?](#what-kind-of-support-does-microsoft-provide-for-azure-iot-edge-for-linux-on-windows-eflow)
2. [How can I apply updates to EFLOW?](#how-can-i-apply-updates-to-eflow)
3. [How often will I need to take EFLOW updates?](#how-often-will-i-need-to-take-eflow-updates)
4. [Can I use IoT Hub Device Update with EFLOW?](#can-i-use-iot-hub-device-update-with-eflow)
5. [Can updates be downloaded and installed manually?](#can-updates-be-downloaded-and-installed-manually)
6. [What state will the EFLOW VM be in when I restart the host machine?](#what-state-will-the-eflow-vm-be-in-when-i-restart-the-host-machine)
7. [Can I report bugs?](#can-i-report-bugs)
8. [How can I debug issues with EFLOW?](#how-can-i-debug-issues-with-eflow)
9. [How can I check the EFLOW version?](#how-can-i-check-the-eflow-version)
10. [How can I install a Linux package?](#how-can-i-install-a-linux-package)
11. [Issue: Update failed to install](#issue-update-failed-to-install)
12. [Issue: Reboot the EFLOW VM from inside VM will stop the VM but won't start again](#issue-reboot-the-eflow-vm-from-inside-vm-will-stop-the-vm-but-wont-start-again)
13. [Issue: Unreachable EFLOW VM after feature update](#issue-unreachable-eflow-vm-after-feature-update)
14. [Issue: Double EFLOW Installation](#issue-double-eflow-installation)
15. [Issue: EFLOW VM is running out of space](#issue-eflow-vm-is-running-out-of-space)
16. [Issue: Systemd-Journald high memory usage](#issue-systemd-journald-high-memory-usage)
17. [Issue: Reboot after feature update won't start the WSSDAgent](#issue-reboot-after-feature-update-wont-start-the-wssdagent)
18. [Issue: DNS name resolution failed](#issue-dns-name-resolution-failed)
18. [Issue: DNS name resolution with MCR](#issue-dns-name-resolution-with-mcr)
<br/>

#### What kind of support does Microsoft provide for Azure IoT Edge for Linux on Windows (EFLOW)?

Review our support in the [EFLOW Support](https://docs.microsoft.com/azure/iot-edge/iot-edge-for-linux-on-windows#support) section.
<br><br>

#### How can I apply updates to EFLOW?

ELFOW updates are released and installed automatically using Microsoft Update.  To receive EFLOW updates, the Windows host should be configured to receive updates for other Microsoft products. To turn on this option, use these steps:
 1) Open Settings on Windows 10
 2) Select Updates & Security
 3) Select Windows Update
 4) Select Advanced options
 5) Turn on the _Receive updates for other Microsoft products when you update Windows_.	 
<br/><br/>

#### How often will I need to take EFLOW updates?
EFLOW has a monthly cadence for the LTS version. All the updates should be applied in order to get the next update. For example, if you are in version 1.1.2106.0, and want to get to version 1.1.2109.0, you’ll have to install 1.1.2107.0 and 1.1.2108.0 before getting to the latest one. All this is handled by Microsoft Update, and there's no user interaction needed.  
<br/>

#### Can I use IoT Hub Device Update with EFLOW?
No, EFLOW uses Microsoft Update for the Windows host and A/B Update for Linux VM. The Windows update also triggers the A/B update, so no extra steps are needed for installing this update. 
<br/><br/>

#### Can updates be downloaded and installed manually?
Yes, updates can be downloaded using [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=Azure%20IoT%20Edge).
<br/><br/>

#### What state will the EFLOW VM be in when I restart the host machine?
The lifecycle of the EFLOW VM is managed by our EFLOW installation. On every reboot of the Windows host OS, we will make sure the EFLOW VM is in the same state as it was before the reboot.
<br/><br/>


#### Can I report bugs?

Yes, you can report bugs using our [EFLOW GitHub Issues](https://github.com/Azure/iotedge-eflow/issues) page. Ensure to follow our guidelines of [Microsoft Open Source Code of Conduct.](https://opensource.microsoft.com/codeofconduct/) and use our [EFLOW Issue Templates](https://github.com/Azure/iotedge-eflow/tree/main/.github/ISSUE_TEMPLATE).
<br><br>


#### How can I debug issues with EFLOW?

Start by checking that all the minimum requirements are being met. Also, review our [EFLOW Installation & Configuration](https://github.com/Azure/iotedge-eflow/wiki) guide. If you want advanced debugging and troubleshooting, it's possible to establish an SSH connection to the EFLOW VM and access the VM logs.
<br><br>

#### How can I check the EFLOW version?
1. Open Settings on Windows 10
2. Select _Add or Remove Programs_
3. Select _Azure IoT Edge_ app
4. Check the version number
<br><br>

#### How can I install a Linux package?
CBL-Mariner does not support Apt-Get but rather TDNF as its package manager.  That said, we have purposefully removed the package manager as we do not support modifications to the EFLOW VM image composition.  We do our servicing through Microsoft Update and swap the previous image with the new image using A – B updates.  Doing so would wipe out any composition changes that you would make if you could.
<br><br>

#### Issue: Update failed to install
Start by checking the reason for the update failure by following these steps:
 1) Open Settings on Windows 10
 2) Select Updates & Security
 3) Select Windows Update
 4) Check for "Status" of _Azure IoT Edge for Linux on Windows Update_

If the update failed because of a _"Download error"_, ensure you have sufficient free space on your disk (~300 Mb), and you aren't experiencing connectivity problems. 

If the update failed because of an _"Installation error"_, ensure you have access to the EFLOW VM (check the VM has IP assigned, and you can establish an SSH connection) and retry.
<br><br>

#### Issue: Reboot the EFLOW VM from inside VM will stop the VM but won't start again
If the user runs `sudo reboot` or `sudo shutdown -r now` from inside the VM, the VM will shut down but won't start again. If this happens, the user will have to start the EFLOW VM manually using the `Start-EflowVm`. In order to reboot the EFLOW VM, the suggested way is to always use `Stop-EflowVm` and then `Start-EflowVm`.
<br><br>

#### Issue: Unreachable EFLOW VM after feature update
If the user runs the `Set-EFlowVmFeature` to turn on/off a feature of the EFLOW VM, the VM will become unreachable. If this happens, the user will have to start the _wssdagent_ manually or reboot the Windows host.
<br><br>

#### Issue: Double EFLOW Installation
EFLOW [1.1.2108.0](https://github.com/Azure/iotedge-eflow/releases/tag/1.1.2108.0) introduced a bug that results in having two instances of EFLOW. This is not a supported scenario and will prevent EFLOW from working correctly. To fix this issue, use the following instructions:
1) Download [Microsoft Program Install and Uninstall](https://support.microsoft.com/en-us/topic/fix-problems-that-block-programs-from-being-installed-or-removed-cca7d1b6-65a9-3d98-426b-e9f927e1eb4d)
2) Run the downloaded tool
3) Select _Next_ and wait for the problem detection to end
4) Select _Uninstalling_
5) Wait for problem detection ends (can take some minutes)
6) Select _Azure IoT Edge LTS_ from the list
7) Select _Yes, try uninstall_ and wait for the uninstallation to finish 
8) Repeat previous steps with the second installed instance of EFLOW
<br/><br/>

#### Issue: EFLOW VM is running out of space
EFLOW installation will use 16GB VHDX by default. You can change the Disk Size during deployment time, using the `-vmDiskSize`and assigning the size in GB.

Furthermore, we've found that Docker logs size can be an issue.  To limit Docker logs size, check [Docker - Configure logging drivers](https://docs.docker.com/config/containers/logging/configure/).
<br/><br/>

#### Issue: Systemd-Journald high memory usage
Journald is architected so that the memory usage is bound to the possible maximum of the active log file (the one currently written to). This value can be correlated to the setting of "SystemMaxFileSize" under journald configuration. The lower the value is, the less of the working memory the journald will use. 

By default, the value of "SystemMaxFileSize" is 1/8 of the maximum total logs size (1GB in CBL-Mariner by default), so journald at most will map 250MB (125MB for active system journal + 125MB for active user journal) into the working memory. This value can be changed to meet the user requirements. 

To modify the value, follow these steps:

1) Modify _/etc/systemd/journald.conf_ to add **"SystemMaxFileSize"** to indirectly cap the journald memory usage
2) `sudo systemctl daemon-reload`
3) `sudo systemctl restart systemd-journald`
4) `sudo journalctl --rotate`
<br/><br/>

#### Issue: Reboot after feature update won't start the WSSDAgent
When the host reboots after a feature update, it's possible that the wssdagent service won't start. If that's the case, the user won't be able to connect to the EFLOW VM or Start/Stop the VM.
To fix it, there are two alternatives:
1. Manually start the Service (Open Services -> Look for WSSD Agent Service -> Restart the service)
2. Reboot the Windows host.
<br/><br/>


#### Issue: DNS name resolution failed
If the user EFLOW VM DNS resolution is not working, it may be a DNS misconfiguration issue. To set a specific DNS Server IP address use the following command:

> `Invoke-EflowVmCommand "echo DNS=<dns-server-ip> | sudo tee /etc/systemd/resolved.conf -a && sudo systemctl restart systemd-resolved && sudo systemctl restart docker"`

<br/>

#### Issue: DNS name resolution with MCR
If the user is suspecting they are hitting this issue, assume they have a suspecting domain name. (E.g., "westus2.api.cognitive.microsoft.com"), first they can run the following to make sure the DNS queries not going through:

`Invoke-EflowVmCommand "sudo docker network create my_network && sudo docker run --network my_network --rm tutum/dnsutils nslookup westus2.api.cognitive.microsoft.com"`

Server:         127.0.0.11 
Address:        127.0.0.11#53

Non-authoritative answer:
*** Can't find westus2.api.cognitive.microsoft.com: No answer

(There are Docker logs which can be more accurately identifying the issue, but it comes with more steps to set up.)

If they see this "No answer" in the response, then they can try to apply their reachable DNS server by the following two methods:

*  Method 1: Apply the DNS setting globally to the EFLOW VM
> `Invoke-EflowVmCommand "echo DNS=8.8.8.8 | sudo tee /etc/systemd/resolved.conf -a && sudo systemctl restart systemd-resolved && sudo systemctl restart docker"`
*  Method 2: Apply the DNS setting individually for a IoT Edge Module - For more information check [Option 2: Set DNS server in IoT Edge deployment per module](https://docs.microsoft.com/en-us/azure/iot-edge/troubleshoot-common-errors?view=iotedge-2020-11)
