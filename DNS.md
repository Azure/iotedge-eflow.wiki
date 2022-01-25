## Table of Contents
1. [How can I check the EFLOW VM DNS Servers?](#how-can-i-check-the-eflow-vm-dns-servers]
2. [Issue: DNS name resolution failed](#issue-dns-name-resolution-failed)
3. [Issue: DNS name resolution with MCR](#issue-dns-name-resolution-with-mcr)
<br/>


#### How can I check the EFLOW VM DNS Servers?
To check the DNS servers assigned to the EFLOW VM, from inside the EFLOW VM, use the command: `resolvectl status`

The command's output will show a list of the DNS servers configured for each interface. In particular, it's essential to check the eth0 interface status, which will be the default interface for communication.

Check the IP addresses of the "Current DNS Servers" and "DNS Servers" fields of the list. If there's no IP, or the IP is not a valid DNS server IP address, then the DNS service won't work. 

![Resolvctl](https://github.com/Azure/iotedge-eflow/blob/main/samples/interop-textmsg-consoleapp/Documentation/Images/Resolvctl.png)
 

#### Issue: DNS name resolution failed
If the user EFLOW VM DNS resolution is not working, it may be a DNS misconfiguration issue. To set a specific DNS Server IP address use the following command:

> `Invoke-EflowVmCommand "echo DNS=<dns-server-ip> | sudo tee /etc/systemd/resolved.conf -a && sudo systemctl restart systemd-resolved && sudo systemctl restart docker"`

<br/>

#### Issue: DNS name resolution with MCR
If the user is suspecting they are hitting this issue, assume they have a suspecting domain name. (E.g., "westus2.api.cognitive.microsoft.com"), first they can run the following to make sure the DNS queries not going through:

`Invoke-EflowVmCommand "sudo docker network create my_network && sudo docker run --network my_network --rm tutum/dnsutils nslookup westus2.api.cognitive.microsoft.com"`

Server:         127.0.0.11 
Address:        127.0.0.11#53

Non-authoritative answer:
*** Can't find westus2.api.cognitive.microsoft.com: No answer

(There are Docker logs which can be more accurately identifying the issue, but it comes with more steps to set up.)

If they see this "No answer" in the response, then they can try to apply their reachable DNS server by the following two methods:

*  Method 1: Apply the DNS setting globally to the EFLOW VM
> `Invoke-EflowVmCommand "echo DNS=8.8.8.8 | sudo tee /etc/systemd/resolved.conf -a && sudo systemctl restart systemd-resolved && sudo systemctl restart docker"`
*  Method 2: Apply the DNS setting individually for a IoT Edge Module - For more information check [Option 2: Set DNS server in IoT Edge deployment per module](https://docs.microsoft.com/en-us/azure/iot-edge/troubleshoot-common-errors?view=iotedge-2020-11)