## Table of Contents
1. [Can I share files or folders between the Windows host and the EFLOW VM?](#can-i-share-files-or-folders-between-the-windows-host-and-the-eflow-vm)
2. [How can I get some sample apps to test the interoperability between the Windows host and the EFLOW VM?](#how-can-i-get-some-sample-apps-to-test-the-interoperability-between-the-windows-host-and-the-eflow-vm)
3. [Where can I find examples of serial passthrough on EFLOW?](where-can-i-find-examples-of-serial-passthrough-on-eflow)
4. [Issue: Interoperability WinIoT samples with EFLOW - Instructions are for either WSL2 or Ubuntu VM](#issue-interoperability-winiot-samples-with-eflow---instructions-are-for-either-wsl2-or-ubuntu-vm)
5. [Issue: The IoT Edge modules couldn’t be installed](#issue-the-iot-edge-modules-couldnt-be-installed)
6. [Issue: Can't connect container running inside EFLOW VM from the host machine](#issue-cant-connect-container-running-inside-eflow-vm-from-the-host-machine)
<br>

#### Can I share files or folders between the Windows host and the EFLOW VM?  

Since the Azure EFLOW VM uses enhanced mode, it's possible to enable Integration Services and share a Windows host folder directly with the Azure EFLOW VM.  Check out how to [Share devices with your virtual machine](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/enhanced-session-mode) using Hyper-V.
<br><br>

#### How can I get some sample apps to test the interoperability between the Windows host and the EFLOW VM?

Check our [Windows IoT samples](https://aka.ms/winiotsamples) apps.
<br><br>

#### Where can I find examples of serial passthrough on EFLOW?
Check our [serial passthrough sample](https://github.com/Azure/iotedge-eflow/tree/main/samples/serial).
<br><br>


#### Issue: Interoperability WinIoT samples with EFLOW - Instructions are for either WSL2 or Ubuntu VM

Although the documentation states that the samples are for WSL2 or Ubuntu, the details should be similar for using these samples in EFLOW. We plan to move and adapt these samples from [WinIotSamples](https://aka.ms/winiotsamples) to [Azure EFLOW](https://github.com/Azure/iotedge-eflow) soon.  
<br>

#### Issue: The IoT Edge modules couldn’t be installed

In the case the IoT Edge modules cannot be downloaded and installed to the EFLOW VM because of network issues, check that the EFLOW VM has internet connectivity. If the problem persists, try resetting the EFLOW VM. 
<br><br>

#### Issue: Can't connect container running inside EFLOW VM from the host machine

Two possible problems could be limiting connectivity.  
- Start by establishing an SSH session to the EFLOW VM and run the command `ifconfig`. Check the IP address and the hostname. If the VM has an External vSwitch, it will have its own IP address and can be accessed remotely, whereas an Internal vSwitch shares the IP address with the host. 
- The second problem could be related to the VM firewall depending on the ports that your data fields are published for.  This may require opening extra ports in the VM using iptables.
 
