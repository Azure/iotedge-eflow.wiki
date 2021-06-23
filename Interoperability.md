## Table of Contents
1. [Can I share files or folders between the Windows host and the EFLOW VM?](#can-i-share-files-or-folders-between-the-windows-host-and-the-eflow-vm)
2. [How can I get some sample apps to test the interoperability between the Windows host and the EFLOW VM?](#how-can-i-get-some-sample-apps-to-test-the-interoperability-between-the-windows-host-and-the-eflow-vm)
3. [Where can I find examples of serial passthrough on EFLOW?](where-can-i-find-examples-of-serial-passthrough-on-eflow)
4. [Issue: The IoT Edge modules couldn’t be installed](#issue-the-iot-edge-modules-couldnt-be-installed)
5. [Issue: Can't connect container running inside EFLOW VM from the host machine](#issue-cant-connect-container-running-inside-eflow-vm-from-the-host-machine)
<br>

#### Can I share files or folders between the Windows host and the EFLOW VM?  

As we moved to our GA version, we are not supporting file/folder sharing anymore. However, it is something that we may include in the future. Still, you can share data between Windows apps and Linux modules using our interoperability sample code; please them at [EFLOW Interoperability samples](https://aka.ms/AzEFLOW-Samples).
<br><br>

#### How can I get some sample apps to test the interoperability between the Windows host and the EFLOW VM?

Check our [EFLOW Interoperability samples](https://aka.ms/AzEFLOW-Samples) apps.
<br><br>

#### Where can I find examples of serial passthrough on EFLOW?
Check our [serial passthrough sample](https://github.com/Azure/iotedge-eflow/tree/main/samples/serial).
<br><br>



#### Issue: The IoT Edge modules couldn’t be installed

If the IoT Edge modules cannot be downloaded and installed to the EFLOW VM because of network issues, check that the EFLOW VM has internet connectivity. If the problem persists, try resetting the EFLOW VM. 
<br><br>

#### Issue: Can't connect container running inside EFLOW VM from the host machine

Two possible problems could be limiting connectivity.  
- Start by establishing an SSH session to the EFLOW VM and run the command `ifconfig`. Next, check the IP address and the hostname. If the VM has an External vSwitch, it will have its own IP address and can be accessed remotely, whereas an Internal vSwitch shares the IP address with the host. 
- The second problem could be related to the VM firewall depending on the ports that your data fields are published for.  This may require opening extra ports in the VM using iptables.
 
