Before starting with creating a course, a few things need to known beforehand like the types and number of VMs needed for the course, the number of interfaces to be set up for each VM and the img image files for each VM. Once everything is on the table, we can proceed with the course creation.

**1. adding entries to the database**

The first table in the database that needs to be edited is **vital_course**. Here, create a new entry for the new course and take note of the **course_id** that you have assigned to it.

_The steps that follow needs to be repeated for each VM that needs to be created for the course._

After creating a course, the **vital_virtual_machine_type** table needs to be checked. If the type of VM that we need for the course already exists in the table, then we can simply make note of the **type id** and move on to the next step. If this is not the case, then we need to create a new row inside this table and add a png image of the VM icon in the *** folder. 

Once the type id and the course_id are known, we can start editing the **vital_virtual_machine** table. Create a new entry in the table using the above information. Here, make note of the assigned **virtual_machine_id**. 

**2. Creating the conf file**

The clean conf files for all the courses in the system lie in    

 `/mnt/vlab-datastore/vital/vm_conf/clean`    

Navigate to this directory and pick up any existing conf file inside the clean folder. Open it in a text editor like nano or vim, edit it according to the requirements and simply save it under a new name. 

As a naming convention, we save all new conf files as course-id_vm-id.conf. Once a student registers for a course, a new conf file is created outside the clean folder with the student_id appended to its name. 

**3. Creating the qcow file** 

The qcow files are stored in    

`/mnt/vlab-datastore/vital/vm_dsk/clean`

To create a new qcow file, we will make use of the img file of the VM. The img files are stored at `/mnt/vlab-datastore/OS_images`. This folder does not need to be confused with the `/home/OS_images` folder as this folder too points to the same location using a symlink.

Type in the following command to create a new qcow file

`qemu-img create -f qcow2 -o compat=0.10,backing_file=/mnt/vlab-datastore/OS_images/file_name.img /mnt/vlab-datastore/vital/vm_dsk/clean/file_name.qcow`    

**NOTE: This command has to be carried out on any one of the Xen server and not the web server**

We follow the same naming convention for a qcow file as that of a conf file, that is, couse-id_vm-id.qcow. As with the conf files, here too a new qcow file is created outside the clean folder with the student_id appended on student registration.

**4. Network Configuration**

Next, we need to set up the network interfaces. To do that, first, create a new entry in the **vital_network_configuration** table using the relevant course_id and the virtual_machine_id. Take note of the network_id that was assigned to this entry as we will be using it to modify the .dhcpd files. 

Now modify the .dhcpd files so that the DHCP server can assign an IP address to the VM via the virtual interface connected to the course bridge. The .dhcpd files are stored in `/home/vlab_scp/vmnet_conf/vlab-natdhcp/`. 

Open up an existing .dhcpd file in a text editor and edit it according to the course.

Keep in mind that a single entry for a particular VM in the **vital_network_configuration** table will create only one virtual interface for the VM. In order to create multiple interfaces, create multiple entries in the table for the same VM.

**5. Bringing up the network**

Once we have configured the virtual network, we need to bring up the course bridge on each Xen server. We will be running a few commands for that. However, before doing this make sure that the status of teh course in the **vital_course** is set to **ACTIVE**.

Once this is ensured run the following command on **EACH** Xen server. 

`sudo start vital_on_xen_start` 

What this command essentially does is, run the on_xen_startup.sh script in the xen-api folder and bring up the entire course network for the course on Xen and create all the necessary bonds. In case of errors, we can always check the log file. To access the log file just type in 

`sudo tail -100 /var/log/upstart/vital_on_xen_start.log`

We also need to set up communication lines between the Xen server and the web server. In other words, we need to create bonds on the web server too. To do this, we run the following command on the web server which executes the on_web_server_startup.sh script. 

`sudo start vital_on_sever_start`

If everything goes fine you will see the course bond being created without any problems. In case of errors, check the logs by 

`sudo tail -100 /var/log/upstart/vital_on_server_start.log`

You can check the logs to troubleshoot problems arising in the vital web console by 

`sudo tail -100 /var/log/upstart/vital/vital.log`





