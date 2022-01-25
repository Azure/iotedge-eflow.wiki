## Table of Contents
1. [What kind of support does Microsoft provide for Azure IoT Edge for Linux on Windows (EFLOW)?](#what-kind-of-support-does-microsoft-provide-for-azure-
18. [Issue: DNS name resolution failed](#issue-dns-name-resolution-failed)
18. [Issue: DNS name resolution with MCR](#issue-dns-name-resolution-with-mcr)
<br/>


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