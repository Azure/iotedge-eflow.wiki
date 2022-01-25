## Table of Contents
1. [How can I apply updates to EFLOW?](#how-can-i-apply-updates-to-eflow)
2. [How often will I need to take EFLOW updates?](#how-often-will-i-need-to-take-eflow-updates)
3. [Can I use IoT Hub Device Update with EFLOW?](#can-i-use-iot-hub-device-update-with-eflow)
4. [Can updates be downloaded and installed manually?](#can-updates-be-downloaded-and-installed-manually)
5. [Issue: Update failed to install](#issue-update-failed-to-install)
6. [Issue: Unreachable EFLOW VM after feature update](#issue-unreachable-eflow-vm-after-feature-update)
7. [Issue: Reboot after feature update won't start the WSSDAgent](#issue-reboot-after-feature-update-wont-start-the-wssdagent)
<br/>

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

#### Issue: Update failed to install
Start by checking the reason for the update failure by following these steps:
 1) Open Settings on Windows 10
 2) Select Updates & Security
 3) Select Windows Update
 4) Check for "Status" of _Azure IoT Edge for Linux on Windows Update_

If the update failed because of a _"Download error"_, ensure you have sufficient free space on your disk (~300 Mb), and you aren't experiencing connectivity problems. 

If the update failed because of an _"Installation error"_, ensure you have access to the EFLOW VM (check the VM has IP assigned, and you can establish an SSH connection) and retry.
<br><br>

#### Issue: Unreachable EFLOW VM after feature update
If the user runs the `Set-EFlowVmFeature` to turn on/off a feature of the EFLOW VM, the VM will become unreachable. If this happens, the user will have to start the _wssdagent_ manually or reboot the Windows host.
<br><br>

#### Issue: Reboot after feature update won't start the WSSDAgent
When the host reboots after a feature update, it's possible that the wssdagent service won't start. If that's the case, the user won't be able to connect to the EFLOW VM or Start/Stop the VM.
To fix it, there are two alternatives:
1. Manually start the Service (Open Services -> Look for WSSD Agent Service -> Restart the service)
2. Reboot the Windows host.