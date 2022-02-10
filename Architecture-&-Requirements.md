## Table of Contents
1. [What are the core components of  Azure IoT Edge for Linux on Windows (EFLOW)?](#what-are-the-core-components-of-azure-iot-edge-for-linux-on-windows-eflow)
2. [What are the minimum requirements for running EFLOW?](#what-are-the-minimum-requirements-for-running-eflow)
3. [Can I run EFLOW inside a VM?](#can-i-run-eflow-inside-a-vm)
4. [Can I run EFLOW inside Azure Stack HCI?](#can-i-run-eflow-inside-azure-stack-hci)
5. [What is the Linux running inside the EFLOW VM?](#what-is-the-linux-running-inside-the-eflow-vm)
6. [What is the recommended RAM memory needed?](#what-is-the-recommended-ram-memory-needed)
7. [How should I set the size of the EFLOW VM?](#how-should-i-set-the-size-of-the-eflow-vm)
8. [What is the disk partition setup?](#what-is-the-disk-partition-setup)
<br/>

#### What are the core components of Azure IoT Edge for Linux on Windows (EFLOW)?

Review the architecture in the [EFLOW Components](https://docs.microsoft.com/azure/iot-edge/iot-edge-for-linux-on-windows#components) section.
<br><br>

#### What are the minimum requirements for running EFLOW?

Check the minimum requirements in the [EFLOW Prerequisites](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-on-windows#prerequisites) section.
<br><br>

#### Can I run EFLOW inside a VM?

Yes, it's possible to deploy an EFLOW instance inside a VM using nested virtualization. Make sure you configure nested virtualization correctly. For more information, see the [Nested virtualization for Azure IoT Edge for Linux on Windows](https://docs.microsoft.com/azure/iot-edge/nested-virtualization) guide.
<br><br>

#### Can I run EFLOW inside Azure Stack HCI?

Yes, Azure Stack HCI is based on Windows Server, so it's supported. To install and provision a device using Azure Stack HCI, follow the [Install and provision Azure IoT Edge for Linux on a Windows device](https://docs.microsoft.com/azure/iot-edge/how-to-install-iot-edge-on-windows) guide.

_There are some bugs reported and we are currently working to fix them in our next update. The reported problems are:_
* _WAC installation is not supported, so use the PowerShell option._
* _The PowerShell `Deploy-Eflow` script may fail somewhere during the first run, but succeeds the second time._*

<br>

#### What is the Linux running inside the EFLOW VM?

The Linux virtual machine is based on Microsoft's first-party CBL-Mariner operating system. For more information, please visit [CBL-Mariner docs](https://github.com/microsoft/CBL-Mariner).
<br><br>

#### What is the recommended RAM memory needed?
	  
EFLOW VM  requires a minimum of 1 GB of free memory for the virtual machine to start.  If it has less than 1 GB free, then the VM will fail to start since the host can't allocate the requested memory to the VM. Furthermore, it's important to highlight that the amount of RAM that needs to be allocated to the VM is highly dependent on the workload that is being deployed o the VM.
<br><br>

#### How should I set the size of the EFLOW VM?
In EFLOW 1.2 we introduced new deployment parameters to make it easier to specify the disk space available to the IoT Edge workloads via the VM's data partition. 

_vmDataSize_ is an optional parameter of deploy-eflow, which sets the maximum data partition size of the resulting hard disk, in GB. You can find more information about its usage [in our PowerShell documentation.](https://docs.microsoft.com/en-us/azure/iot-edge/reference-iot-edge-for-linux-on-windows-functions?view=iotedge-2020-11#deploy-eflow) 

_vmDiskSize_ can continue to be used. However, please note that
* The valid range and defaults have changed due to changes in the system partitions between EFLOW 1.1 ane EFLOW 1.2.  
* vmDiskSize sets the logical disk size of the VM. It does not represent the physical space the VM will consume.
* Both parameters cannot be used at the same time as they are mutually exclusive.

<br>

#### What is the disk partition setup?
EFLOW is made up of 2 main partitions “rootfs”, and “data”. In this format, rootfs is mounted to “/” and data is mounted to “/var”. EFLOW rootfs is read-only and data is readable and writeable. Because we need write access to  /etc, /home, and /root for our expected use cases, write access for these 3 directories is done by overlaying them onto our data partition specifically to the directory  /var/.eflow/overlays. The end result of this is that users can write anything to /etc, /boot, /home, and /var.

For example, in EFLOW 1.1

1. /dev/sda1 -> boot
2. /dev/sda2 -> rootfsA (read only)
3. /dev/sda3 -> rootfsb (not mounted at the same time as rootfs A)
4. /dev/sda4 -> A/B Update (partition for the update to go so we always have enough space for it)
5. /dev/sda5 -> Data (gets migrated between ab updates and is r/w)


EFLOW 1.2 introduces an updated partition layout optimized for security and performance.
![image](https://user-images.githubusercontent.com/7762651/153499893-3cbc08f5-8e3c-4765-9d73-d91dd316a8af.png)



