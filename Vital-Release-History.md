__2.0.3__
* Bugzilla introduced to keep track of bugs and enhancements
* Fixed logging and auditing issues
* Fixed bugs 1,2,5,6,10
* Enabled Auto shutdown VMs - Users will be blocked from vital if they do not shutdown VMs and log off after each use
* Admin functions - Provision to provide Notification messages to all users of vital

***
__2.0.2__
* _Old vital completely cut over_
* Vital platform supports SFTP account creation while vital registration
* User self service for password reset
* Started support for multiple networks within a single course in addition to the class network
* New Load Balancer Module to use 5 Xen servers for providing virtualization
* Supports 4 different courses including - ___Network Security, Programming Languages, Penetration Testing and Advanced Project : CAIDA Network Packet Data Analytics___
* New User Manual published on wiki

***
__2.0.1__
* _Old vital under cut over stage. Network Security course still runs on old vital_
* Vital platform starts to support multiple VMs for any course
* All VMs connected to a single Class network that provides SFTP access from VMs
* Fix for mouse displacement
* VM disks now stored in GlusterFS saving valuable server resources
* _Supports Network Security (CentOS) VM_

***
__2.0.0.beta__
* New open source online labs module. Code repository on Github
* New Vital platform supporting multiple courses with a single VM and no network interfaces
* User registration module which supports a single user to be registered for multiple courses
* Virtualization provided by single Xen server (No Load Balancing)