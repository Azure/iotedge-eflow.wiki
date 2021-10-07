## How to assign a new NIC to the EFLOW VM?

To assign a new NIC to the EFLOW VM, there are two steps needed. 

1. Add a new network to the VM. You can do that by using the `Add-EflowNetwork` command. This is the main command to assign a virtual switch network to the EFLOW VM. 

#### Add-EflowNetwork

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
| vswitchType| **External** or **Internal** | Type of the virtual switch. |

<br/>

2. Add a new network endpoint to the VM.  You can do that by using the `Add-EflowVmEndpoint` command. This is the main command to assign a new network VM endpoint to the EFLOW VM. 

#### Add-EflowVmEndpoint

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
| vendpointName| String | Name of the Endpoint. |
| ip4Address| IPv4 Address in the range of the DCHP Server Scope | Static Ipv4 address of the EFLOW VM. |
| ip4PrefixLength| IPv4 Prefix Length of the subnet | Ipv4 subnet prefix length, only valid when static Ipv4 address is specified. |
| ip4GatewayAddress| IPv4 Address of the subnet gateway | Gateway Ipv4 address, only valid when static Ipv4 address is specified. |

<br/>

## How to list assigned NICs to the EFLOW VM?

#### Get-EflowNetwork

List the networks assigned to the EFLOW VM.

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |

<br/>

#### Get-EflowVmEndpoint
List the network interfaces/endpoints assigned to the EFLOW VM

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |


## How to remove an assigned NIC to the EFLOW VM?

To remove an assigned NIC from the EFLOW VM, there are two steps needed. 

2. Remove the network endpoint from the VM.  You can do that by using the `Remove-EflowVmEndpoint` command. This is the main command to remove a network VM endpoint to the EFLOW VM. 

#### Add-EflowVmEndpoint

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vendpointName| String | Name of the Endpoint. |

<br/>

2. Remove the network from the VM. You can do that by using the `Add-EflowNetwork` command. This is the main command to assign a virtual switch network to the EFLOW VM. 

#### Remove-EflowNetwork

| Parameter | Accepted values | Comments |
| --------- | --------------- | -------- |
| vswitchName| String  | Name of the virtual switch. |
