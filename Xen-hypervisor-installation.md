Please make sure that you understand The Xen Project and its workings. You can start by reading [Xen Wiki](https://wiki.archlinux.org/index.php/xen).

_Run the commands mentioned below as a privileged user (ideally root)._

# Installing Xen
## Installing Xen package from `apt`

The Xen-hypervisor package can be installed by using

`apt-get install xen-hypervisor-amd64`

After the package is successfully downloaded, a server reboot needs to be performed. this can be done by

`reboot`

After reboot, the Xen-hypervisor should be successfully installed. You can use 

`xl list`

to ensure that dom0 is running on Xen.

## Installing the Xen package Manually (Compiling from Source)

### Compile Xen from source

The package can be installed manually by following the instructions on
[Xen Wiki](https://wiki.xenproject.org/wiki/Compiling_Xen_From_Source).

After downloading of the source code, follow the instructions below (tested on Xen v4.18):

_Adapted from and improved upon the [Xen Wiki](https://wiki.xenproject.org/wiki/Compiling_Xen_From_Source)._

```
# Install dependencies
apt install libsystemd-dev     # system development library
apt build-dep xen              # xen dependencies
apt install ninja-build        # ninja

# configure Xen installation
./configure --enable-systemd

# install Xen on the machine
make install
```

### Update grub config
```
update-grub                          # regenerate the GRUB menu entries for all installed kernels (entries with Xen Hypervisor are added)
grep menuentry /boot/grub/grub.cfg   # get the menu entry from `/boot/grub/grub.cfg` for booting with Xen
# On Ubuntu 22.04, it is `Ubuntu GNU/Linux, with Xen hypervisor`

## /etc/default/grub
GRUB_DEFAULT="Ubuntu GNU/Linux, with Xen hypervisor"


update-grub                          # regenerate the GRUB menu entries
```

# Install supporting packages

## Install qemu utils (used for creating and managing .qcow files for Xen VMs)

```sudo apt-get install qemu-utils```

## Install bridge-utils

After installing the Xen-hypervisor, the bridge-utils package needs to be installed.

`apt install bridge-utils vlan`

## Update hosts

Navigate to `/etc/hosts` and update entries for all Vital related hosts.


## Install python packages

### Upgrade python (if required)

Before proceeding further, check which version of Python is installed on the client machine. Vital is developed using Python 3.10.12, older versions need to be updated.

```sudo apt-get upgrade python```

Once the correct version Python is installed on the client machine, we can proceed by installing **_pip_**, the package installer for Python, and **_virtualenv_**.

### Install pip (python package manager)

```sudo apt-get install python-pip```

### Install utils to create python virtual environments

```pip install virtualenv virtualenvwrapper```

The virtualenv package enables the creation of an isolated Python virtual environment such that there is no conflict between the dependencies of different projects. The virtualenv wrapper is an additional set of commands that make working with virtualenv much easier. 

For more information on virtualenv, click [here](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

### Updating Ubuntu terminal startup files

To navigate to the Ubuntu terminal startup files you need to type in 

`vi /root/.bashrc`

We need to update the .bashrc file by adding in the following lines of code at the very end.
```
    export WORKON_HOME=~/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh
```
After editing the file, run it by using the below command. This will update the bash profile to work with the virtualenvwrapper.

`source ~/.bashrc`

Now we are ready to create the Vital virtual environment on Xen.

#### Creating the Vital virtual environment

Create a virtual environment called **_Vital_** inside the `/home/vital/` directory. To create a virtual environment we use the command  __(Maybe this need to be updated. Check)__

`mkvirtualenv vital`

This command will create a virtual environment called **_vital_** inside the **_~/.virtualenvs/_** directory. To start working on this virtual environment we can simply type in 

`workon vital`

Next, type in 

`pip install psycopg2==2.7.5 pyxs pyzmq`

This command installs a Python package called **_psycopg_** which is a PostgreSQL database adapter. 

We can use the command `deactivate` to exit from this virtual environment. 

To know about additional functionalities inside the virtual environment, click [Here](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

#### Install Git, download Xen-API Code and give access

First create a vlab user and give it sudo permissions, then login as the vlab user

Then, create the following directory structure

`mkdir log source`

Then, install Git by typing in 

`sudo apt-get install git`

Change to the source directory and then clone the git repository for Xen-API

`git clone https://github.com/vital2/xen-api`

A Xen-API directory is created in the 

Inside this directory is another directory named **_scripts_**. Execution access has to be provided for all the files inside this directory. We can do this by using the command **_chmod_** with the proper arguments.

`chmod +x scripts`

To check whether proper access is granted to the folder, use `ls -l`

#### Updating config.ini file

Verify the IP address of the machine is the set to the address of the machine, the IP Address of the SFTP servers being used.

Update the IP address of the created Xen Machines in the `/etc/host`, `/<<vlab_user_home>>/config.ini` files of the web server and the Xen Machines.

#### Giving Xen access to the database

`sudo apt-get postgresql-client`

On the PostgreSQL installation navigate to `cd /etc/postgresql/<<version>>/main/pg_hba.conf` and verify that the access login permissions are provided for the Xen Server IP's.

#### Creating upstart jobs

Get root permissions, Install postgres client `sudo apt-get install postgresql-client`. Navigate to the systemd folder of the **Xen Machine** `cd /etc/systemd/system/` and check whether the services for the Vital Jobs are present, if not copy them from an existing vital installation. Or if you're installing for the first time follow the below steps

* Create a service by `sudo vi /etc/systemd/system/vital_on_xen_start.service` and add the below to the file.
```
[Unit]
Description=vital course network start service
After=network.target

[Service]
Type=simple
ExecStart=<<Path to the installed xen-api from github above>>/xen-api/scripts/on_xen_startup.sh

[Install]
WantedBy=multi-user.target
```
* Create a service by `sudo vi /etc/systemd/system/vital_xen_api.service` and add the below to the file.
```
[Unit]
Description=vital start xen-api
After=network.target

[Service] 
ExecStart=/root/.virtualenvs/vital/bin/python <<Path to the installed xen-api from github above>>/xen-api/xen_api_rpc.py

[Install]
WantedBy=multi-user.target
```

Finally, restart the apache2 service `sudo systemctl restart vital_listen_xen_stats apache2` on the **web server** to pick up the updated changes.

<details>

<summary> DEPRECATED: Set up VLAN </summary>

**Note: Bridge and bond creation is handled with `netplan` in newer Ubuntu versions (>22.04).**

Once `vlan` is installed, we need to configure the network interfaces. In order to do this, we need to navigate to the file `/etc/network/interfaces` and update the file to support Vital installation.

```
auto eth2

iface eth2 inet manual
        bond-master bond0

auto bond0
iface bond0 inet static
        address <<Internal IP Address for the Xen Server>>
        netmask <<Internal Netmask for the Xen Server>>
        gateway <<Internal Gateway Address for the Xen Server>>
        dns-nameservers 8.8.8.8
        bond-mode active-backup
        bond-miimon 100
        bond-slaves none
```

Here, we create a bond that is attached to the eth2 with the bond being the master. For more information please visit [VLAN Wiki](https://wiki.archlinux.org/index.php/VLAN).

</details>

<details>
<summary> DEPRECATED: Install GlusterFS client </summary>

First, install the GlusterFS client application by typing in

`sudo apt-get install glusterfs-client`

After the installation is complete, we need to create a mount point where we will mount the remote storage volume on the client computer. This is done by creating a new directory called **_vlab-datastore_** inside the existing `/mnt` directory. 

`sudo mkdir /mnt/vlab-datastore`

Now we can mount the GlusterFS remote storage in this directory by typing in 

`sudo mount -t glusterfs <<IP Address/HostName for the Gluster Master Server>>:volume1 /mnt/vlab-datastore`

To check whether glusterFS is mounted in the correct location, we can use the **_df_** command.

Additionally, we can also login to one of the Gluster machines(say 128.238.66.30) and probe the other one by typing in

`sudo gluster peer probe <<IP Address>>` 

</details>