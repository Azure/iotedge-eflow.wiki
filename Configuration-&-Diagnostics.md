## Table of Contents
1. [How can I configure EFLOW VM's network?](#how-can-i-configure-eflow-vms-network)
2. [How can I know the EFLOW VM's IP address?](#how-can-i-know-the-eflow-vms-ip-address)
3. [How can I get information about the EFLOW VM's switch?](#how-can-i-know-the-eflow-vms-ip-address)
4. [Issue: Can't configure static IP and MTU for EFLOW VM](#issue-cant-configure-static-ip-and-mtu-for-eflow-vm)
5. [Issue: Lost SSH connectivity after creating an IpVlan inside the EFLOW VM](#issue-lost-ssh-connectivity-after-creating-an-ipvlan-inside-the-eflow-vm)
6. [Issue: Unreachable wssdagent](#issue-unreachable-wssdagent)
7. [Issue: IoT Edge module with CUDA support: OCI runtime create failed](#issue-iot-edge-module-with-cuda-support-oci-runtime-create-failed)
<br>

#### How can I configure EFLOW VM's network?	  

The EFLOW VM uses CBL-Mariner, which includes _systemd-networkd_ for networking-related tasks. For more information about networking, visit [sytemd-networkd page](https://wiki.archlinux.org/index.php/systemd-networkd)
<br><br>

#### How can I know the EFLOW VM's IP address?	  

You can use the PowerShell command `Get-EflowVmAddr`.
<br><br>

#### How can I get information about the EFLOW VM's switch?	  

You can get extra information about the switch and IP address using Hyper-V Manager
1. Open PowerShell as an Administrator
2. Run the following command: `(Get-EflowVmName)+'Interface' | Get-EflowNetworkInterface | Format-List`
<br><br>



#### Issue: Can't configure static IP and MTU for EFLOW VM

To configure a static IP, follow these steps:
1. Create a new .network* file with the eht0 selector.  For more information on creating and configuring a network file, check [systemd-networkd docs](https://wiki.archlinux.org/index.php/systemd-networkd). 
2. Configure the interface parameters
3. Once created and saved, restart the systemd-network.service using the command `systemctl restart systemd-networkd`	 
<br>

#### Issue: Lost SSH connectivity after creating an IpVlan inside the EFLOW VM

This problem is related to the _ipvlan _configuration.  By default,  _ipvlan _does not assign unique MAC addresses to the created subinterfaces and uses the same MAC address of the EFLOW VM eht0 interface. For more information, check [MacVlan vs. IpVlan docs](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fhicu.be%2Fmacvlan-vs-ipvlan&data=04%7C01%7Cfcabrera%40microsoft.com%7C7828c0b412544a20778908d8dd1c6942%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637502461392353350%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=bul0%2FxIJfq%2FOxm1uzN%2F0cjufq4wCJ5OpeQhO9VBy3JU%3D&reserved=0).

To solve this problem, use a _macvlan_ with a bridge connection. Using a  _macvaln_, all the newly created subinterfaces will have a new randomized MAC, preventing problems with Hyper-V configurations. 
<br/><br>

#### Issue: Unreachable wssdagent
To solve this problem, follow these steps:
1. Run Services.msc as an Administrator
2. Find the WSSD Agent Service, set the Startup Type to Automatic
3. On the left, start the service; no reboot is required.
<br/><br>

#### Issue: IoT Edge module with CUDA support: OCI runtime create failed
To solve this problem, follow step 11 on [Configure and run a module on GPU on Azure Stack Edge Pro device](https://docs.microsoft.com/en-us/azure/databox-online/azure-stack-edge-gpu-configure-gpu-modules). 

<br/><br/>

## How to assign a new NIC to the EFLOW VM?

To assign a new NIC to the EFLOW VM, there are two steps needed. 

1. Add a new network to the VM. You can do that by using the `Add-EflowNetwork` command. This is the main command to assign a virtual switch network to the EFLOW VM. 

### Add-EflowNetwork

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
| vswitchType| **External** or **Internal** | Type of the virtual switch. |

2. Add a new network endpoint to the VM.  You can do that by using the `Add-EflowVmEndpoint` command. This is the main command to assign a new network VM endpoint to the EFLOW VM. 

### Add-EflowVmEndpoint

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
| vendpointName| String | Name of the Endpoint. |
| ip4Address| IPv4 Address in the range of the DCHP Server Scope | Static Ipv4 address of the EFLOW VM. |
| ip4PrefixLength| IPv4 Prefix Length of the subnet | Ipv4 subnet prefix length, only valid when static Ipv4 address is specified. |
| ip4GatewayAddress| IPv4 Address of the subnet gateway | Gateway Ipv4 address, only valid when static Ipv4 address is specified. |




