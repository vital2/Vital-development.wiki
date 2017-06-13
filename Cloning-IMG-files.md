We are using virtual box CLI to clone IMG files on the web server.    

1. Generate a VDI file by spinning up the VM on virtual box in your local machine using an ISO file. This VDI file will serve as the base image for the clones, therefore, any basic configuration like enabling ip forwarding or creating new user can be done on this file.    

2. Transfer the VDI file form your local machine to the Vital web server using SFTP. Make sure you move the file to `/home/OS_images/` after the sftp is complete.   

3. Once the VDI file is in place, navigate to the `/home/OS_images/` folder on the web server and use the following command to create clones    
`VBoxManage clonemedium <in_file.vdi> <out_file.img> --format RAW`    
**NOTE: Use this command only on the web server. It would not work on the Xen servers. Also, it might take a while for the cloning to be completed.**    

4. The clones generated using the above command will have separate UUIDs and hence will be unique. Each clone can then be configured separately for separate VMS and be used in the course.    

