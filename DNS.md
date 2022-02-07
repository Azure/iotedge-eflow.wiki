## Table of Contents
1. [How can I check the EFLOW VM DNS Servers?](#how-can-i-check-the-eflow-vm-dns-servers)
2. [How can I check if DNS resolution is working?](#how-can-i-check-the-eflow-vm-dns-servers)
3. [How can I configure the EFLOW VM DNS Servers?](#how-can-i-configure-the-eflow-vm-dns-servers)
4. [Issue: DNS name resolution failed](#issue-dns-name-resolution-failed)
5. [Issue: DNS name resolution with MCR](#issue-dns-name-resolution-with-mcr)

***

### :warning: Important
_By default, the EFLOW Linux virtual machine has no DNS configuration. Deployments using DHCP will try to obtain the DNS configuration propagated by the DHCP server. Please check your DNS configuration to ensure internet connectivity._

***



#### How can I check the EFLOW VM DNS servers?
To check the DNS servers assigned to the EFLOW VM, from inside the EFLOW VM, use the command: `resolvectl status`

The command's output will show a list of the DNS servers configured for each interface. In particular, it's important to check the _eth0_ interface status, which will be the default interface for the VM communication.

Check the IP addresses of the "_Current DNS Servers_" and "_DNS Servers_" fields of the list. If there's no IP, or the IP is not a valid DNS server IP address, then the DNS service won't work. 

![Resolvctl](https://github.com/Azure/iotedge-eflow/blob/main/samples/interop-textmsg-consoleapp/Documentation/Images/Resolvctl.png)

<br/>

#### How can I check if DNS resolution is working?
There are multiple ways to check the DNS resolution. 

First, from inside the EFLOW VM, use the `resolvectl query` command to query a specific URL. For example, to check if the name resolution is working for the address _microsoft.com_, use the `resolvectl query microsoft.com` command. The output should be something similar to the following:

```
microsoft.com: 40.112.72.205
               40.113.200.201
               13.77.161.179
               104.215.148.63
               40.76.4.15

-- Information acquired via protocol DNS in 1.9ms.
-- Data is authenticated: no
```

Secondly, you can use the `dig` command to query a specific URL. For example, to check if the name resolution is working for the address _microsoft.com_, use the `dig microsoft.com` command. The output should be something similar to the following:

```
; <<>> DiG 9.16.22 <<>> microsoft.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36427
;; flags: qr rd ra; QUERY: 1, ANSWER: 5, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;microsoft.com.                 IN      A

;; ANSWER SECTION:
microsoft.com.          0       IN      A       40.112.72.205
microsoft.com.          0       IN      A       40.113.200.201
microsoft.com.          0       IN      A       13.77.161.179
microsoft.com.          0       IN      A       104.215.148.63
microsoft.com.          0       IN      A       40.76.4.15

;; Query time: 11 msec
;; SERVER: 127.0
```

Finally, you can use the `nslookup` command to perform DNS queries and receive domain names, IP addresses, or any other specific DNS Records. For example, to query the _microsoft.com_ address, use the `nslookup microsoft.com`

```
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   microsoft.com
Address: 40.112.72.205
Name:   microsoft.com
Address: 40.113.200.201
Name:   microsoft.com
Address: 13.77.161.179
Name:   microsoft.com
Address: 104.215.148.63
Name:   microsoft.com
Address: 40.76.4.15
```

<br/>

#### How can I configure the EFLOW VM DNS Servers?
The EFLOW VM uses the _systemd-resolved_ service to manage the DNS resolution. For more information about this service, check [Systemd-resolved](https://wiki.archlinux.org/title/Systemd-resolved).

To set up a specific DNS Server address, edit the _/etc/systemd/resolved.conf_ and change the following section with your own DNS Server IP Address
```
[Resolve]
#DNS=
```
E.g If your DNS Server IP is 192.168.0.240
```
[Resolve]
DNS=192.168.0.240
```
After saving the new configuration, make sure to restart the _systemd-resolved_ service:

`sudo systemctl restart systemd-resolved`


<br>

#### Issue: DNS name resolution failed
If the EFLOW VM DNS resolution is not working, it may be due to a DNS misconfiguration issue. To set a specific DNS Server IP address from an elevated PowerShell session, use the following command:

`Invoke-EflowVmCommand "echo DNS=<dns-server-ip> | sudo tee /etc/systemd/resolved.conf -a && sudo systemctl restart systemd-resolved && sudo systemctl restart docker"`

<br/>

#### Issue: DNS name resolution with specific Microsoft Container Registry
If you suspect you are hitting this issue, assume you have a suspecting domain name (E.g., "_westus2.api.cognitive.microsoft.com_"). First,  run the following PS cmdlet to make sure the DNS queries are not going through:

`Invoke-EflowVmCommand "sudo docker network create my_network && sudo docker run --network my_network --rm tutum/dnsutils nslookup westus2.api.cognitive.microsoft.com"`

```
Server:         127.0.0.11 
Address:        127.0.0.11#53

Non-authoritative answer:
*** Can't find westus2.api.cognitive.microsoft.com: No answer
```

If you see this "_Non-authoritative answer_" in the response, then you can try setting the DNS Server manually by the following two methods:

*  **Method 1:** _Apply the DNS setting globally to the EFLOW VM:_

     `Invoke-EflowVmCommand "echo DNS=<DNS-Server-IP-Address> | sudo tee /etc/systemd/resolved.conf -a && sudo systemctl restart systemd-resolved && sudo 
 systemctl restart docker"`

*  **Method 2:** _Apply the DNS setting individually for an IoT Edge Module:_

     For more information, check [Option 2: Set DNS server in IoT Edge deployment per module](https://docs.microsoft.com/en-us/azure/iot-edge/troubleshoot-common-errors?view=iotedge-2020-11)