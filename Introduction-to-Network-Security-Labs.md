This guide explains the private cloud infrastructure which is setup for Network Security labs. This entire private cloud is set up on the Vital platform and each student gets the exact same replica.

***

***Network Diagram***  

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/NS.jpg" width="600">  

Each student is assigned seven individual VMs with two dedicated network segments. This configuration will be used throughout the class, although not all VMs will be used for all labs. Above is the network map of the various systems and how they are connected. There is also a vulnerable VM which is shared by all students called **Fakebook** which can be accessed at _http://fakebook.vlab.local_

***

***Network Security Labs***

1. [DHCP starvation](https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/DHCP%20Starvation.pdf)  
2. [Port Scanning](https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/Port%20Scanning.pdf)
3. [IPTables](https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/IPTables.pdf)
***

***Virtual Machines***

Here is a brief description about the VM’s and the services they run.

1. **Kali** - _user-id/password_: root/toor    
Kali Linux is a Debian-derived Linux distribution designed for digital forensics and penetration
testing. OpenVAS 9.0 is also installed on Kali and can be accesses at https://localhost:9392

1. **Internal Linux** - username/password : student/student    
The internal machine is an Ubuntu 16.04.2 LTS machine with wireshark and scapy installed.
This machine is behind the internal router and can only access (or be accessed) the student
network if the internal router is turned on.

1. **Ubuntu (linux_student)** - username/password: student/student    
This is a basic Ubuntu 16.04.2 LTS machine with various networking analysis and security tools
installed.

1. **Win XP (xp)** – username/password: poly/[BLANK PASSWORD]    
This is a basic Windows XP machine with various applications installed for class.

1. **Metasploitable2** - username/password : msfadmin/msfadmin    
The Metasploitable virtual machine is an intentionally vulnerable version of Ubuntu Linux
designed for testing security tools and demonstrating common vulnerabilities. You can read
more about the vulnerabilities in this VM at https://community.rapid7.com/docs/DOC-1875

1. **External router (rtr):** - _username/password_: student/student    
External router is needed to access network resources which are outside the student network
(ie, other VITAL servers). This machine also provides DHCP and DNS for the student network
and should be turned on first if networking needs to be enables on the student network

1. **Internal router (int-rtr):** - _username/password_: student/student    
Internal router is needed to access the internal machines from the student network and vice
versa.

Each router is a Ubuntu 16.04.2 LTS machine with 16GB of hard disk space. The services running on each router are listed below:

* **Wireshark** - Wireshark is a free and open source packet analyzer. It is used for network
troubleshooting, analysis, software and communications protocol development, and
education.

* **Scapy** - Scapy is a powerful interactive packet manipulation program. It is able to forge
or decode packets of a wide number of protocols, send them on the wire, capture them,
match requests and replies, and much more. It can easily handle most classical tasks
like scanning, tracerouting, probing, unit tests, attacks or network discovery (it can
replace hping, 85% of nmap, arpspoof, arp-sk, arping, tcpdump, tethereal, p0f, etc.). It
also performs very well at a lot of other specific tasks that most other tools can't handle,
like sending invalid frames, injecting your own 802.11 frames, combining techniques
(VLAN hopping+ARP cache poisoning, VOIP decoding on WEP encrypted channel) etc.

* **Iptables** - iptables is a user-space application program that allows a system
administrator to configure the tables provided by the Linux kernel firewall (implemented
as different Netfilter modules) and the chains and rules it stores

* **Ebtables** - ebtables is an application program used to set up and maintain the tables of
rules (inside the Linux kernel) that inspect Ethernet frames. It is analogous to the
iptables application, but less complicated, due to the fact that the Ethernet protocol is
much simpler than the IP protocol.

* **UFW** or the Uncomplicated Firewall - The default firewall configuration tool for Ubuntu is
ufw. Developed to ease iptables firewall configuration, ufw provides a user friendly way
to create an IPv4 or IPv6 host-based firewall. By default UFW is disabled.

* **Nmap** - Nmap (Network Mapper) is a security scanner, used to discover hosts and
services on a computer network, thus building a "map" of the network. To accomplish its
goal, Nmap sends specially crafted packets to the target host(s) and then analyzes the
responses. The software provides a number of features for probing computer networks,
including host discovery and service and operating-system detection. These features are
extensible by scripts that provide more advanced service detection, vulnerability
detection, and other features. Nmap can adapt to network conditions including latency
and congestion during a scan.

* **OpenSSH** client and server - OpenSSH is a powerful collection of tools for the remote
control of, and transfer of data between, networked computers. OpenSSH is a freely
available version of the Secure Shell (SSH) protocol family of tools for remotely
controlling, or transferring files between, computers. Traditional tools used to accomplish
these functions, such as telnet or rcp, are insecure and transmit the user's password in
cleartext when used. OpenSSH provides a server daemon and client tools to facilitate
secure, encrypted remote control and file transfer operations, effectively replacing the
legacy tools.

* **Quagga** - Quagga is a network routing software suite providing implementations of Open
Shortest Path First (OSPF), Routing Information Protocol (RIP), Border Gateway
Protocol (BGP) and IS-IS for Unix-like platforms, particularly Linux.
**FTP** -The File Transfer Protocol (FTP) is a standard network protocol used for the
transfer of computer files from a server to a client using the client–server model on a
computer network.

* **SNMP** - Simple Network Management Protocol (SNMP) is an Internet-standard protocol
for collecting and organizing information about managed devices on IP networks and for
modifying that information to change device behavior.

* **DHCP** - The Dynamic Host Configuration Protocol (DHCP) is a standardized network
protocol used on Internet Protocol (IP) networks. The DHCP is controlled by a DHCP
server that dynamically distributes network configuration parameters, such as IP
addresses, for interfaces and services.

* **MySQL** - It is an open-source relational database management system (RDBMS).

* **NTP** - Network Time Protocol (NTP) is a networking protocol for clock synchronization
between computer systems over packet-switched, variable-latency data networks

* **SNORT** - Snort is a free and open source network intrusion prevention system (NIPS)
and network intrusion detection system (NIDS).

* **FW-SNORT** - fwsnort translates SNORT rules into iptables rules and generates a shell
script that implements the resulting iptables commands. This ruleset allows network
traffic that matches Snort signatures (i.e. attacks and other suspicious network behavior)
to be logged and/or dropped by iptables directly without putting an interface into
promiscuous mode or queuing packets from kernel to user space.

* **PSAD**- psad is a collection of three lightweight system daemons (two main daemons and
one helper daemon) that run on Linux machines and analyze iptables log messages to
detect port scans and other suspicious traffic.

* **DNS(BIND)** - BIND implements the DNS protocols. The DNS protocols are part of the core Internet standards. They specify the process by which one computer can find another computer on the basis of its name. The BIND software distribution contains all of the software necessary for asking and answering name service questions. See https://www.isc.org/downloads/bind/
