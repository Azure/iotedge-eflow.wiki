## Table of Contents
1. [How can I install EFLOW in a Windows host?](#how-i-can-install-eflow-in-a-windows-host)
2. [Do I need to use the Windows Insider's Program version of Windows Admin Center (WAC)?](#do-i-need-to-use-the-windows-insiders-program-version-of-windows-admin-center)
3. [Issue: EFLOW WAC Deployment wizard disappeared](#issue-eflow-wac-deployment-wizard-disappeared)
4. [Issue: Deployment failed because of errors with the EFLOW VM creation](#issue-deployment-failed-because-of-errors-with-the-eflow-vm-creation)
5. [Issue: Error when checking EFLOW Pre-requisites on a target device](#issue-error-when-checking-eflow-pre-requisites-on-a-target-device)
6. [Issue: Old version of Microsoft Edge browser doesn't work with EFLOW solution for WAC](#issue-old-version-of-edge-browser-doesnt-work-with-eflow-solution-for-wac)
7. [Issue: Certificate Trust problem with Deploy-Eflow - Signature is not valid](#issue-certificate-trust-problem-with-deploy-eflow---signature-is-not-valid)
8. [Issue: EFLOW 1.1.2111.17111 Update - Cannot deploy using static IP](#issue-eflow-11211117111-update---cannot-deploy-using-static-ip)
<br>


#### How can I install EFLOW in a Windows host?
Follow the steps in [Install and provision Azure IoT Edge for Linux on a Windows device](https://docs.microsoft.com/azure/iot-edge/how-to-install-iot-edge-windows-on-windows) to set up a device with IoT Edge for Linux on Windows.
<br><br>

#### Do I need to use the Windows Insider's Program version of Windows Admin Center?

No, the latest version of WAC has support for Azure IoT Edge for Linux on Windows. You can download the latest version using the [Try Windows Admin Center](https://www.microsoft.com/evalcenter/evaluate-windows-admin-center) page.
<br/><br>

#### Issue: EFLOW WAC Deployment wizard disappeared

If the wizard disappears, there's no way to bring it up again. The solution is to start the deployment process again. Before reinstalling,  we need to begin by removing EFLOW from the target device by following these steps: 
1. Open Settings on Windows 10
2. Select Add or Remove Programs
3. Select Azure IoT Edge app
4. Select _Uninstall_

 Once the Azure IoT Edge app is correctly removed from the target device, we can start the deployment again.
<br><br>

#### Issue: Deployment failed because of errors with the EFLOW VM creation

 This error could be related to multiple things. However, it's generally attributed to turned off virtualization or having some issues with virtualization settings inside UEFI/BIOS.
 
 - If running Windows 10 on bare-metal: [Enable Hyper-V on Windows 10](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v ).
 - If running Windows Server on bare-metal: [Install the Hyper-V role on Windows Server]( https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-the-hyper-v-role-on-windows-server).
 - If running inside a VM: [Turn on Nested Virtualization](https://docs.microsoft.com/azure/iot-edge/nested-virtualization)

If the problem persists, check that the virtualization is correctly configurated in the UEFI/BIOS settings. You can check if Intel Virtualization is enabled without going to BIOS in Windows 10 using the following [guide](https://stackoverflow.com/questions/49005791/how-to-check-if-intel-virtualization-is-enabled-without-going-to-bios-in-windows).

Another potential cause of the problem is the lack of storage needed for the VM to be installed.  If you're using the default EFLOW disk size 10 GB), check you have the available 12 GB needed in your targeted drive. If not, free up some space and try again, or use another drive.

Also, check the minimum requirements. It's important to allocate the necessary memory (check [Architecture & Requirements](./Architecture-&-Requirements)). However, it's important not to allocate all the host memory to the VM.
<br><br>	

#### Issue: Error when checking EFLOW Pre-requisites on a target device

Generally, this problem is caused by a lack of connection to the Windows host. To verify connectivity, start by trying to establish a connection to the Windows target device using WAC. If a connection can't be established, then try to troubleshoot the target device connectivity. 	  
<br>
 
#### Issue: Old version of Edge browser doesn't work with EFLOW solution for WAC

The latest versions of Microsoft Edge (Windows 10, version 1709 or later), Google Chrome, and Microsoft Edge Insider are tested and supported on Windows 10 for WAC. For more information, check out [WAC Docs](https://docs.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview).
<br><br>

#### Issue: Certificate Trust problem with Deploy-Eflow - Signature is not valid
1.	Run CertMgr on a machine that has internet connectivity
2.	Expand Trusted Publisher \ Certificates folder
3.	Open Certificate Issued To Microsoft Corporation
4.	Open Certificate Path and verify that the certificate chain is complete showing the following

![MicrosoftCert](https://github.com/Azure/iotedge-eflow/blob/main/samples/interop-textmsg-consoleapp/Documentation/Images/MicrosoftCert.png)

5.	Open Details tab and select Copy to File
6.	In the Certificate Export Wizard click Next
7.	Select DER encoded binary X.509 (.CER) then select Next
8.	Save file as “Trusted Publisher” then select Next then Finish and OK to confirm Export
9.	Return to Certificate Path tab and select Microsoft Code Signing PCA 2011 and select View Certificate
10.	Repeat steps 5-8 naming this one “Intermediate CA”
11.	Select OK to close this certificate returning back to the view of #4 above
12.	Select Microsoft Root Certificate Authority 2011 and select View Certificate
13.	Repeats steps 5-8 naming this one “Root CA”
14.	Close all certificates and CertMgr
15.	Copy all three certificates to the target device you need to repair.
16.	On the Target device right click on “Root CA” and select Install Certificate
17.	Store Location = Local Machine and select Next
18.	Select Place all certificates in the following store then select Browse and choose Trusted Root Certification Authorities, OK then Next and Finish and OK to confirmation
19.	Right click on “Intermediate CA” and select Install Certificate
20.	Store Location = Local Machine and select Next
21.	Select Place all certificates in the following store then select Browse and choose Intermediate Certificate Authorities, OK then Next and Finish and OK to confirmation
22.	Right click on “Trusted Publisher” and select Install Certificate
23.	Store Location = Local Machine and select Next
24.	Select Place all certificates in following store then select Browse and choose Trusted Publishers, OK then Next and Finish and OK to confirmation
25.	Now run CertMgr on the target device 
26.	Under Trusted Publishers\Certificates open Microsoft Corporation and select Certification Path.  You should see the same thing from step 4 above.
<br><br>

#### Issue: EFLOW 1.1.2111.17111 Update - Cannot deploy using static IP
The EFLOW [1.1.2111.17111 update](https://github.com/Azure/iotedge-eflow/releases/tag/1.1.2111.17111) introduced a bug in the way we handle Static IP. This bug is only present in fresh MSI installations. 

To use Static IP on Server SKUs, use the following instructions:

1. Deploy EFLOW VM using Static IP
2. Deployment will fail due to unable to establish an SSH connection between the Windows host and the EFLOW VM.
3. Open an elevated PowerShell session
4. Run the following commands:
```powershell
Remove-Module AzureEflow
Import-Module AzureEflow.psm1
Update-EflowVMConfig -vmSizeDefinition Custom
````

To use Static IP on Client SKUs, use the following instructions:

1. Install EFLOW [1.1.2109.0 update](https://github.com/Azure/iotedge-eflow/releases/tag/1.1.2109.0). You can download the MSI from [here](https://aka.ms/AzEFLOW-1_1_2109_0).
2. Deploy EFLOW using Static IP.
3. Turn on the MU updates, and get EFLOW updated to the latest version.
