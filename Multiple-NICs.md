### :warning: Important
**Multiple NIC support is a feature that is currently in beta version.** **The PowerShell functions below may change in the future.** **Do not use this feature for Production deployments.**

<br/>

## How to assign a new NIC to the EFLOW VM?

To assign a new NIC to the EFLOW VM, two steps are needed. 

1. Add a new network to the VM. You can do that by using the `Add-EflowNetwork` command. This is the main command to assign a virtual switch network to the EFLOW VM. 

#### Add-EflowNetwork

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
| vswitchType| **External** or **Internal** | Type of the virtual switch. |

E.g. To add a new _External_ switch name _ExtEFLOW_ the command would be: `Add-EflowNetwork -vSwitchName ExtEFLOW -vswitchType External`.

<br/>

2. Add a new network endpoint to the VM.  You can do that by using the `Add-EflowVmEndpoint` command. This is the main command to assign a new network VM endpoint to the EFLOW VM. 

#### Add-EflowVmEndpoint

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
| vendpointName| String | Name of the Endpoint. |
| ip4Address| **(Optional)** IPv4 Address in the range of the DCHP Server Scope | Static Ipv4 address of the EFLOW VM. |
| ip4PrefixLength|  **(Optional)** IPv4 Prefix Length of the subnet | Ipv4 subnet prefix length, only valid when static Ipv4 address is specified. |
| ip4GatewayAddress|  **(Optional)** IPv4 Address of the subnet gateway | Gateway Ipv4 address, only valid when static Ipv4 address is specified. |

E.g. To add a new _EFLOWExternalEndpoint_ network endpoint based on the _ExtEFLOW_ switch, using static IP (192.168.0.2 - GW: 192.168.0.1) the command would be: `Add-EflowVmEndpoint -vSwitchName ExtEFLOW -vendpointName EFLOWExternalEndpoint -ip4Address 192.168.0.2 -ip4PrefixLength 24 -ip4GatewayAddress 192.168.0.1`.


<br/>

## How to list assigned NICs to the EFLOW VM?

#### Get-EflowNetwork

List the networks assigned to the EFLOW VM.

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| **(Optional)** String  | Name of the virtual switch. |

#### Get-EflowVmEndpoint
List the network interfaces/endpoints assigned to the EFLOW VM.

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| **(Optional)** String  | Name of the virtual switch. |

<br/>


## How to remove an assigned NIC to the EFLOW VM?

To remove an assigned NIC from the EFLOW VM, two steps are needed. 

1. Remove the network endpoint from the VM.  You can do that by using the `Remove-EflowVmEndpoint` command. This is the main command to remove a network VM endpoint to the EFLOW VM. 

#### Remove-EflowVmEndpoint

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vendpointName| String | Name of the Endpoint. |

<br/>

2. Remove the network from the VM. You can do that by using the `Remove-EflowNetwork` command. This is the main command to assign a virtual switch network to the EFLOW VM. 

#### Remove-EflowNetwork

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
