This page will guide you through the steps you need to take for creating a course which already exists in Vital, but needs to be updated. For example you have got requirements to create a course Computer Architecture with a list of softwares from the professor teaching that course. First you need to check on Vital if the course exists or not.
If it does exist, you need to follow the below given steps.

### Check if the course is up to date -

Check if you are able to register for the course and are able to use the VM/VMs.
Check if the requirements/software in the VM match the ones that have been asked.
Check if the internet connection works in the VM ( this can be tested by using the ping command)

If the course looks good and all the above checks pass, you are all set, if not follow the below steps.

### Step 1 : Download the iso file using wget command  
This iso file needs to be of the Operating system that is required. For example it can be Ubuntu (desktop or server) as per the need, windows etc. Using iso files for a live server is recommended.
You can download this file into your directory.
Downloading has to be done in the file server not web server
Here is the location - file:/mnt/
An example has been shown below

<img width="733" alt="Screenshot 2024-02-01 at 3 55 44 PM" src="https://github.com/vital2/Vital-development/assets/30898271/a65662ea-06e3-46a0-9fe0-c4606bc1224d">

### Step 2 : Create a raw empty file with fallocate command  
You can use the below command to create an empty file, we will be booting this empty file with our iso file later.

fallocate -l <size> <file_name>

### Step 3 : Updating the configuration file 
Ssh into xen server, and go to /mnt/vlab-datastore/vital/vm_conf. This folder contains the configuration files for all the courses. You need to search for the conf file for the course you are updating for your vital user id. 
For example 2098_10_5.conf , in this conf file, 2098 is my user id for vital, and 10 is the course id. Now I need to search for such a conf file and then copy this to my directory.
Meanwhile you can change the name of this original file by renaming it as 2098_10_5.conf.orig

<img width="733" alt="Screenshot 2024-02-01 at 3 55 44 PM" src="https://github.com/vital2/Vital-development/assets/30898271/304e084d-c4fc-453d-b905-fe5f2a4eb702">

Now change the copy of the conf that you have created. 
Change #disks line and include both raw and iso image
For example -
disk = [ 'file:/mnt/vlab-datastore/OS_images/PL2023.img,xvda,w','file:/mnt/vlab-datastore/hj2359/ubuntu-22.10-desktop-amd64.iso,hdc:cdrom,r' ]

In the above example PL2023.img is our raw image and ubuntu-22.10-desktop-amd64.iso is our iso file.

Once you have made these changes, go paste this file in its original location, which is /mnt/vlab-datastore/vital/vm_conf

### Step 4 : Boot the machine and installation of the OS 
Login to the vital website and go to the course, boot the machine and install ubuntu or any other OS. As you start the installation of the OS, you will keep getting steps follow them and complete the installation.
After installing the live server ubuntu you will have to follow the following steps to install GUI in the server so that it acts as ubuntu desktop which is more user friendly.

### Install and set up Display Manager 
A display manager is an application that starts the display server, launches the desktop, and manages user authentication. The default is a resource-intensive display manager. To conserve system resources, consider a lighter tool, such as LightDM.

To install the LightDM display manager, type:

sudo apt install lightdm

### Install GUI on Ubuntu Server
With a display manager installed, proceed to install a GUI. The sections below contain instructions for the most common Linux desktop environments.

LXDE is a desktop environment with a very lightweight GUI. Use LXDE if you need a graphical interface but want to minimize the impact on system memory and CPU.

To install LXDE on Ubuntu, use the following command:

sudo apt install lxde

### Step 5 : Updating the conf file again
Go to the same location as before for the conf file. Find the conf file you edited. Now remove iso file from the disks line. Save and exit.

### Step 6 : Boot again on vital website
Follow the same steps as before for booting the VM, now you will see that the installation was already done.
In the VM, check if the internet is working using the ping command.
Install all the required softwares.
Remove automatic software updates in settings.

### Step 7 : Follow up steps and qemu file creation

Move image (.img) file to OS_images
Create qemu file with new course name, an example has been given below

qemu-img create -f qcow2 -o compat=0.10,backing_file=/mnt/vlab-datastore/OS_images/file_name.img /mnt/vlab-datastore/vital/vm_dsk/clean/<courseid_vmid>.qcow

Put it in clean directory

Make raw file read only

The course is now created and ready to be used.

### Follow the following steps if you need to create some new VMs in an existing course 

To add a new VM to the existing course, data entries need to be updated in the database, this can be done through Navicat

Adding entries to the database-

After creating a course, the vital_virtual_machine_type table needs to be checked. If the types of OSes that we need for the VMs already exist in the table, then we can simply make note of the typeid and move on to the next step. If this is not the case, then we need to create an entry for the new OS inside this table and add a png image of the OS logo (i.e. ubuntu, debian, windows) in the STATIC folder of the source code.

Once the type id and the course_id are known, we can start editing the vital_virtual_machine table. Here we will make use of the courseid and typeid noted.

Create a new row in the table using the above information. Here, make note of the assigned unique virtual_machine_id.

Each entry in the vital_virtual_machine table signifies a single VM. Hence, the number of new rows that are entered in the table should be equal to the number of VMs needed for the course.
