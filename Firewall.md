## Table of Contents
1. [How can I configure EFLOW VM's firewall?](#how-can-i-configure-eflow-vms-firewall)
2. [How can I persist iptables rules?](#how-can-i-persist-iptables-rules)
3. [Issue: Difficulty configuring firewall port entry for Azure EFLOW VM](#issue-difficulty-configuring-firewall-port-entry-for-azure-eflow-vm)
4. [Issue: Unable to ping the EFLOW VM from Windows host](#issue-unable-to-ping-the-eflow-vm-from-windows-host)
5. [Issue: Failed device discovery using multicast](##issue-failed-device-discovery-using-multicast)
<br/><br/>


#### How can I configure EFLOW VM's firewall?

The EFLOW VM uses CBL-Mariner, which includes an _iptables_ based firewall. For more information about _iptables_,  visit [iptables page](https://linux.die.net/man/8/iptables).

Also, there is a sample PowerShell cmdlet to set up EFLOW VM firewall rules directly from the Windows host. For more information, check [Eflow-Util](https://github.com/Azure/iotedge-eflow/tree/main/eflow-util).
<br/><br/>

#### How can I persist iptables rules?
In order to persist the iptables rules across reboots, follow these steps:
 1. SSH into the EFLOW VM using the PowerShell `Connect-EflowVm` command.
 2. Once inside the VM, you can check the current rules using the `sudo iptables -L` command.
 3. Finally, to save persist the rules, use the `sudo iptables-save | sudo tee /etc/systemd/scripts/ip4save` command.
<br/><br/>

#### Issue: Difficulty configuring firewall port entry for Azure EFLOW VM

To configure a port rule in the EFLOW VM's firewall, follow these steps:
 1) Instantiate and run an Azure EFLOW VM
 2) From another device on the same subnet, broadcast message on UDP port X
 3) Connect to the EFLOW VM and run `sudo iptables -A INPUT -p udp --dport X -j ACCEPT` and check the received packages again. You should now receive the UDP traffic on port X.
<br><br> 

#### Issue: Unable to ping the EFLOW VM from Windows host

 By default, IMCP Ping traffic is rejected by the ELFOW VM firewall. Therefore, to ping the VM, you'll need to add a rule into the VM's firewall. 
 1. SSH into the EFLOW VM using the PowerShell `Connect-EflowVm` command.
 2. Once inside the VM, run the following command to accept ICMP Pings traffic: `sudo iptables -A INPUT -p icmp --icmp-type 8 -s 0/0  -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT`
 3. You can check if the rule was added using the `sudo iptables -L` command.
 4. Try again after adding the rule; your traffic should be accepted now and getting a response in the Windows host. 	  
<br/>

#### Issue: Failed device discovery using multicast
  
Generally, these network problems are related to the firewall's configuration.  

First, to do device discovery via multicast, the Hyper-V VM must be configured to use an external switch:
`Deploy-Eflow -vswitchType External -vswitchName "External Virtual Switch"`

Second, the IoT Edge custom module must be configured to use the host network via the container create options:
```
{
  "HostConfig": {
    "NetworkMode": "host"
  },
  "NetworkingConfig": {
    "EndpointsConfig": {
      "host": {}
    }
  }
}
```

Lastly, the firewall must be configured to allow the traffic specific to your device discovery.  For example, for SNMP multicast discovery, the following rules would be set:
* `sudo iptables -A INPUT -p udp --dport 161 -j ACCEPT`
* `sudo iptables -A INPUT -p tcp --dport 161 -j ACCEPT`
* `sudo iptables -A INPUT -p udp --sport 161 -j ACCEPT`
* `sudo iptables -A INPUT -p tcp --sport 161 -j ACCEPT`

If discovery is still not working, try completely disabling the firewall with the following commands to troubleshoot.
```
sudo iptables -F
sudo iptables -X
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
```

To persist your firewall changes,  see [Save iptables firewall rules permanently](https://www.cyberciti.biz/faq/how-to-save-iptables-firewall-rules-permanently-on-linux/).