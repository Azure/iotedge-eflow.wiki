## Table of Contents
1. [Can I establish an SSH connection to the EFLOW VM](#can-i-establish-an-ssh-connection-to-the-eflow-vm)
2. [Issue: Can't SSH EFLOW VM using username and password](#issue-cant-connect-eflow-vm-using-username-and-password)
3. [Can I use the Connect-EflowVm command from a different user account than the one that was used for deployment isn't working?](#can-i-use-the-connect-eflowvm-command-from-a-different-user-account-than-the-one-that-was-used-for-deployment-isnt-working)
<br/>

#### Can I establish an SSH connection to the EFLOW VM?

Yes, to establish an SSH connection to the EFLOW VM using PowerShell from the Windows host. 

* ##### Method 1: SSH using WAC - We do not support this method anymore.

* ##### Method 2: SSH using PowerShell from the Windows host
    1. Open a new PowerShell prompt
    2. Use the command `Connect-EflowVm`
<br><br>

#### Issue: Can't SSH EFLOW VM using username and password

It's not possible to establish an SSH connection to the EFLOW VM using a username and password. To establish a connection, use the `Connect-EflowVm` command.
<br><br>

#### Can I use the Connect-EflowVm command from a different user account than the one that was used for deployment isn't working?

No, for security reasons, the only user allowed to use the `Connect-EflowVm` command is the user who created the EFLOW instance.  
<br>

