Before starting with creating a course, the network architecture of the course needs to be known beforehand. For example, the types and number of VMs needed for the course, the number of interfaces to be set up for each VM and their img image files. Once everything is on the table, we can proceed with the course creation.

**1. adding entries to the database**

The first table in the database that needs to be edited is **vital_course**.    
Here is what each column in the table means    
* __id__ - This is a unique id or the __courseid__ that needs to be assigned to each new course. Make note of this id as it will be needed later.    
* __name__ - This column will contain the full name of the course that is being created.    
* __course_number__ - This column includes the course code as it is mentioned in Albert.    
* __registration_code__ - An entry in this column will serve as the registration code that students will need to enter in order to register for the course on vital.       
* __capacity__ - The number in this column signifies the maximum number of students that can register for a given course.
* __start_date__ - This includes the date on which the course is expected to start and students will start to register.    
* __created_date__ - This column includes the date on which the course creation was started.    
* __status__ - While the process of course creation is in progress, the status of this course should be __INACTIVE__. We can change the status to ACTIVE, once the process is complete.    
* __auto_shutdown_after__ - The number in this column signifies the number of hours after which all running vms that are idle, will be automatically shutdown. In this case, 'idle' state is when there is no key press or mouse click for a set period of time.      
* __allow_long_running_vms__ - The default value for this column should always be __'f'__ unless a course has special requirements that need vms to run indefinitely even in idle state. 

After creating a course, the **vital_virtual_machine_type** table needs to be checked. If the types of OSes that we need for the VMs already exists in the table, then we can simply make note of the **typeid** and move on to the next step. If this is not the case, then we need to create an entry for the new OS inside this table and add a png image of the OS logo (i.e. ubuntu, debian, windows) in the **STATIC** folder of the source code.    

Once the type id and the course_id are known, we can start editing the **vital_virtual_machine** table. Here we will make use of the __courseid__ and __typeid__ noted in the above steps.    

Create a new row in the table using the above information. Here, make note of the assigned unique **virtual_machine_id**.    

**Each entry in the vital_virtual_machine table signifies a single VM. Hence, the number of new rows that are entered in the table should be equal to the number of VMs needed for the course.**

**2. Creating new conf files**

The clean conf files for all the courses in the system lie in    

 `/mnt/vlab-datastore/vital/vm_conf/clean`    

Navigate to this directory and pick up any existing conf file inside the clean folder. Open it in a text editor like nano or vim, edit it according to the requirements and simply save it under a new name. Each VM in the course will have a separate conf file.    

As a naming convention, we save all new conf files as *<courseid_vmid>.conf*.   

Once a student registers for a course, a new conf file is created outside the clean folder with the student_id appended to its name.    

**3. Creating new qcow files**     

The qcow files are stored in    

`/mnt/vlab-datastore/vital/vm_dsk/clean`

To create a new qcow2 file, we will make use of the img file of the VM. The img files for all VM OSes should be stored in `/mnt/vlab-datastore/OS_images`. This folder does not need to be confused with the `/home/OS_images` which is nothing but a symlink to the original folder in the /mnt directory.    

ssh into any of the xen servers and type in the following command to create a new qcow2 file

```
qemu-img create -f qcow2 -o compat=0.10,backing_file=/mnt/vlab-datastore/OS_images/file_name.img /mnt/vlab-datastore/vital/vm_dsk/clean/<courseid_vmid>.qcow
```

**NOTE: This command has to be carried out on any one of the Xen servers and NOT on the web server**

We follow the same naming convention for a qcow2 file as that of a conf file, that is, <couseid_vmid>.qcow. As with the conf files, a new qcow2 file is created outside the clean folder with the student_id appended to it after student registration.    

**4. Network Configuration**

Next, we need to set up the network for the course. To do that, first, create a new entry in the **vital_network_configuration** table using the relevant course_id and the virtual_machine_id (this is the id of the VM that is connected to the course bridge).    
 
The important thing to understand here is that each **unique** entry in the column *name* of the **vital_network_confiuration** table can be viewed as a single hub and each row in the table can be viewed as a connection to the hub.    

The first entry that we create for the course in this table contains the VM that is connected to the course bridge and the column *is_course_net* is set to 't' or true (this is set to 'f' for all the entries following the first one).    

Create new entries in the **vital_local_network_mac_address** table having the details of the macid to be assigned to the interfaces of the virtual machines with the **network_configuration_id** corresponding to the id of the created fields in the **vital_network_configuration** table. This should also correspond to the number of interfaces on the created machines apart from the one connected to the course bridge.

Now modify the .dhcpd files so that the DHCP server can assign an IP address to the VM via the virtual interface connected to the course bridge. The .dhcpd files are stored in `/home/vlab_scp/vmnet_conf/vlab-natdhcp/`.    

Open up an existing .dhcpd file in a text editor and edit it using the course_id.  

```
start  10.<course_id>.1.10    
end  10.<course_id>.1.250    
interface  bond0.<course_id>    
option subnet  255.255.255.0    
option router  10.<course_id>.1.1    
option dns  128.238.2.38    
option domain  vital-nat-<course_id>    
option lease  3600    
pidfile  /home/vlab_scpvmnet_conf/run/nat-<course_id>.pid    
lease_file  /home/vlab_scp/vmnet_conf/leases/nat-<course_id>.leases    
```
Save the modified file as *Nat-<course_id>.leases*.        

**5. Bringing up the network**

Once we have configured the virtual network, we need to bring up the course bridge on each Xen server. We will be running a few commands for that. However, before doing this make sure that the status of teh course in the **vital_course** is set to **ACTIVE**.

Once this is ensured run the following command on **EACH** Xen server. 

`sudo systemctl restart vital_on_xen_start` 

What this command essentially does is, run the on_xen_startup.sh script in the xen-api folder and bring up the entire course network for the course on Xen and create all the necessary bonds. In case of errors, we can always check the log file. To access the log file just type in 

`sudo tail -100 /var/log/upstart/vital_on_xen_start.log`

We also need to set up communication lines between the Xen server and the web server. In other words, we need to create bonds on the web server too. To do this, we run the following command on the web server which executes the on_web_server_startup.sh script. 

`sudo systemctl restart vital_on_server_start`

If everything goes fine you will see the course bond being created without any problems. In case of errors, check the logs by 

`sudo tail -100 /var/log/upstart/vital_on_server_start.log`

You can check the logs to troubleshoot problems arising in the vital web console by 

`sudo tail -100 /var/log/upstart/vital/vital.log`





