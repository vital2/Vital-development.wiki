Step1: On the Xen machine create a new disk of size 30GB using command   
"qemu-img create -f qcow2 -o compat=0.10 DataDisk1.qcow 30G"

Step2: Add new disk to the configuration file   
Example : "disk = [ 'tap:qcow2:/mnt/vlab-local/vital/vm_dsk/Computer_Networks.qcow,xvda,w', 'tap:qcow2:/mnt/vlab-local/vital/vm_dsk/DataDisk1.qcow,xvdb,w' ]"

Step3: Boot up the VM and please execute following steps on the VM.  
  

Step4: Run command "sudo fdisk /dev/xvdb"   
Press O and press Enter (creates a new table)   
Press N and press Enter (creates a new partition)   
Press P and press Enter (makes a primary partition)   
Then press 1 (creates 1 partition)    
press Enter and enter (creates it as the 1st and last sectors)    
Finally, press W (this will write any changes to disk)    

Step5: Format new disk by running command "sudo mkfs.ext4 /dev/xvdb1"   

Step6: Run command "sudo blkid /dev/xvdb1" and note the UUID number.    
(output looks like - " /dev/sdb1: UUID="2115bee4-c800-41f5-bcbd-50c64cf843ac" TYPE="ext4" ")

Step7: Run command "sudo gedit /etc/fstab" and add the UUID with mount path to fstab file to mount disk on reboot.    
( The entry should look like "UUID=2115bee4-c800-41f5-bcbd-50c64cf843ac /media/DataDisk1 ext4 defaults 0 2")

Step 9: Execute below commands    
    sudo mkdir /media/DataDisk1    
    sudo chmod -R 777 /media/DataDisk1     
    sudo mount -a     

Finally, reboot the VM and now the additional drive can be accessed.
