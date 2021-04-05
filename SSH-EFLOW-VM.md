## Table of Contents
1. [Can I establish an SSH connection to the EFLOW VM](#can-i-establish-an-ssh-connection-to-the-eflow-vm)
2. [Issue: Can't SSH EFLOW VM using username and password](#issue-cant-ssh-eflow-vm-using-username-and-password)
3. [Can I use the Ssh-EflowVm command from a different user account than the one that was used for deployment isn't working?](#can-i-use-the-ssh-eflowvm-command-from-a-different-user-account-than-the-one-that-was-used-for-deployment-isnt-working)
4. [Issue: SSH into EFLOW VM from an external device](#issue-ssh-into-eflow-vm-from-an-external-device)
<br/>

#### Can I establish an SSH connection to the EFLOW VM?

Yes, to establish an SSH connection to the EFLOW VM using WAC or PowerShell. 

* ##### Method 1: SSH using WAC
    1. Connect to the IoT Edge Device
    2. On the left bar, select the _Command Shell_ option

* ##### Method 1: SSH using PowerShell from the Windows host
    1. Open a new PowerShell prompt
    2. Use the command `Ssh-EflowVm`
<br><br>

#### Issue: Can't SSH EFLOW VM using username and password

It's not possible to establish an SSH connection to the EFLOW VM using a username and password. To establish a connection, just use  the `Ssh-EflowVm` command.
<br><br>

#### Can I use the Ssh-EflowVm command from a different user account than the one that was used for deployment isn't working

No, for security reasons, the only user allowed to use the `Ssh-EflowVm` command is the user who created the EFLOW instance.  
<br>


#### Issue: SSH into EFLOW VM from an external device

There are two approaches to solve this problem. 
 
- **Method 1 (recommend):** Start by establishing a connection to the remote device using Windows Admin Center. Once connected,  use the Command Prompt tool built into the Windows Admin Center to get your remote bash command shell using the command `Ssh-EflowVm`.
 
- **Method 2:** Use a direct connection from our device to the EFLOW VM. To access the EFLOW VM remotely, you first need to make sure that the VM is attached to an external network switch. You also need the RSA Private Key, located in the host machine, under the EFLOW installation folder (_C:\Program Files\Azure IoT Edge_).  With both the IP and the Key, you can run the following command: `ssh -i {path_to_stored_key} iotedge-user@{EFLOW_VM_IP}`

_Additional Info: If the EFLOW VM is attached to an external switch and not to an internal switch (for example, the default switch is an internal switch), the EFLOW VM has a public IP address that is reachable from the outside. With this, you can SSH into the EFLOW VM as you can SSH into other remote machines. The EFLOW deployment procedure attempts to assign the VM an external switch – that can fail if the VM cannot acquire an external IP address through that switch – in this case, it falls back to the default switch, making the VM not reachable from outside_.
<br><br>
