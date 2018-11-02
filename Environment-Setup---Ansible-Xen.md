## Environment Setup : Ansible installation for Xen Servers

This write-up assumes that you are running an Ubuntu 18.04 as the OS and that you have a basic understanding of how Ansible works and later, of course, you can learn on usage.

#### Preparing the clients

Make sure that 

1. The clients are connected to the internet either by having a direct connection to the internet or through the local subnet(VLAN) on the Web server.
2. The SSH Keys are configured on the client servers. that is you have a key based SSH Logins to the servers where you need the Xen to be installed.

For Ex:
Vital Web server is the Master from where the Ansible scripts would be run. Client servers are new servers/fresh installation that need Xen to be installed and configured on them.

This needs to be done to make sure ansible runs fine on the servers where the Xen Project needs to be installed with the Xen-API.

```
sudo apt-get install python ansible
```

#### Installation

You can follow the documentation on the ansible repo to run the playbooks.

After you have run both the installation scripts:- Xen Project Installation and the Xen API installation on just one depending on the requirements follow the steps below to make it available on the Vital Network.

#### Final Steps (On the Clients - Xen Servers)

Update the Network Configuration file located at /etc/netplan/01-netcfg.yaml to have the bond interface and the xenbr0 bridge (required for the course and student network creation). You can refer to example configs from already online Xen Servers or from a copy on the Gluster File Server.

**Note: Make sure that you don't have conflicting IP's on the local network/VLAN as the addresses are all manually assigned**

Update the /etc/hosts file to have common name resolutions. Again, an existing copy can be copied/referred to update the same.

Make a copy of the config file on the gluster file server and create a symlink to the same.

```
sudo cp /mnt/vlab-datastore/vital/xen-config-files/<<parent File name>> /mnt/vlab-datastore/vital/xen-config-files/<<New File name>>
sudo ln -s /mnt/vlab-datastore/vital/xen-config-files/<<New File name>> /home/vital/config.ini
```
