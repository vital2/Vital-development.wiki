**1. Installing the Xen package**

The Xen-hypervisor package can be installed by using 

`sudo apt-get install xen-hypervisor-amd64`

After the package is successfully downloaded, a server reboot needs to be performed. this can be done by

`sudo reboot`

After reboot, the Xen-hypervisor should be successfully installed. You can use 

`sudo xl list`

to ensure that dom0 is running on Xen.

**2.Installing bridge-utils**

After installing the Xen-hypervisor, the bridge-utils package needs to be installed.

`sudo apt-get install bridge-utils`

once the installation is complete, we need to configure te network interfaces. In order to do this, we need to navigate to `/etc/network/interfaces` and update the file with the following changes

**3. Updating grub2**

Next, we need to navigate to `/etc/default/grub` and update the file

**4. Updating hosts**

**5. Installing Gluster FS client**





 



