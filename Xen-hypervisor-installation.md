**1. Installing the Xen package**

The Xen-hypervisor package can be installed by using 

`sudo apt-get install xen-hypervisor-amd64`

After the package is successfully downloaded, a server reboot needs to be performed. this can be done by

`sudo reboot`

After reboot, the Xen-hypervisor should be successfully installed. You can use 

`sudo xl list`

to ensure that domU is running on Xen.

**2.Installing Bridge-utils**

 



