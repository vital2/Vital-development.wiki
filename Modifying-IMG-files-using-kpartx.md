The kpartx utility can be used to modify the file system in the guest OS image files, without needing to spin them up on Xen. It enables the user to mount the disk partition of the guest OS file system on the host OS. Kpartx can be used in the following way    

**Before using kpartx, ensure that the IMG file that needs to be modified, is not being used by another user**    

1. Select the OS IMG file that needs to be modified and map the partitions using the following command    
`kpartx -av <img_file>`    

2. Mount the partitions on the host using    
`mount /dev/mapper/loop0p1 /mnt/tmp/`    

3. **cd** into `/mnt/tmp` and do an **ls** to see if you can see the contents of the file system of the OS image that you wish to modify    

4. Once inside the `/mnt/tmp` folder, change the root so that any accidental modifications of the host OS can be avoided. This can be done by    
`chroot /mnt/tmp`    

5. Now you can make any changes in the file system that are needed.    

6. Once the changes are complete, type `exit` to get out of the changed root.  

7. Close out any editing of files in /mnt/tmp and cd to a directory outside of /mnt/tmp  

8. Unmount the guest OS file system by typing    
`umount /mnt/tmp/`    

**NOTE: Make sure that this command is run outside of the `/mnt/tmp/` directory or it can throw an error. If the umount is not done properly, the files system will not be umounted **    

9. In the end, remove the mappings of the guest OS file system by using    
`kpartx -d <img_file>`    

