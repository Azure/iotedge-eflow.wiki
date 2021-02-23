# PowerShell Commands
## Hyper-V
| Description | Command |
|-------------|---------|
| ​Get Name of EFLOW VM | `Get-VM \| Where-Object { $_.Name -like '*EFLOW'}` |

## Networking
| Description | Command |
|-------------|---------|
| ​Get Virtual Network Switches | `​Get-VMSwitch `|
| ​Get Network Switch Details   | `Get-VM \| Where-Object {$_.Name -like '*EFLOW'} \| Get-VMNetworkAdapter` |​

## Windows
| Description | Command |
|-------------|---------|
| ​Check status of WSSDAgent Service | ​`Get-Service wssdagent` |
