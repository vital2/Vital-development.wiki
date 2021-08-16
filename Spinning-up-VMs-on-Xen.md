This wiki can help you spin up a VM directly on Xen, without registering for a course.

1. The .img file for the VM needs to be ready. Then, create a conf file in the same folder with the same name as the .img file (to avoid confusion) and make the following changes.    

- Check the **memory** and **vcpus** and make sure the values are enough to run the VM    
- Change the **disk** in the conf file and change the path in there so that it is pointing towards the correct 
  .img file that you want to spin up    
- change the **name** for the VM. It is always a good idea to keep the name of the conf file same as the .img file 
  as it helps avoid confusion    
- uncomment the **vif** and make sure that it has a mac id. This mac id needs to be unique. Hence if you spinning 
  up another standalone VM, it needs to be ensured that the mac id for the new VM is different from any existing 
  one.     
  NOTE: To give the VM internet access, it needs to be connected to the **xenbr0** bridge. For this, there needs 
  to be a `bridge=xenbr0` parameter in the vif.    

A complete conf file will look like this    

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/conf%20file.png">    

2. create the virtual machine using the command    
`xl create conf-file`    
For example, to create a metasploitable2 VM, type in    
`xl create metasploitable2.conf`

3. you can check if the created virtual machine is running by using `xl list`    
<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/xl-list.png">    
You need to note down the ID that is assigned to the VM you created from that list. 

4. Once you have the VM ID, run the following command to know on which vnc port is the VM being hosted    
`xenstore-read /local/domain/<<vm-id>>/console/vnc-port`    
Replace the vm-id with the ID noted in the previous step and a port number value will be returned.    
<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/xenstore-read.png">    

This is the port on the Xen machine, where the VM can be accessed. You need to map this port to a port on the web server, as you are going to access the VM via VNC, which is hosted on the webserver. iptables rules need to be modified on the webserver, in order to allow traffic to the port you are choosing.

Currently, iptables file is in dev at the path /home/sahil/iptables.rules. Add a rule in that file and execute it as a shell script

5. Now, go back to the web server and launch a noVNC script to listen on the same port and start receiving. For this, run    
`/var/www/noVNC-0.6.2/utils/launch.sh --listen <<vnc-port>> --vnc <<Xen Machine>>:<<vm-port>>`    
Here replace vm-port with the port number noted in the previous step, Xen Machine with the xen server to connect to and vnc-port with any available port on the web server.

6. Once you have successfully launched the script, the command line output will show a link to directly access the VM. 
<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/launch-vnc-output.png">
Navigate to that link and access the VM



7. To connect to the previously selected `vnc-port`, use NYU VPN or open an ssh tunnel. If you use VPN, go in your browser to:
```
http://<<vital_web_ip>>:<<vnc_port>>/vnc_auto.html
```
Alternatively, you can set up an SSH tunnel. To do that, use your terminal to run the following command:
```shell
ssh -L 127.0.0.1:8001:<<vital_web_ip>>:<<vnc_port>> <<your_username>>@<<vital_web_ip>> -p <<vital_ssh_port>>  
example: ssh -L 127.0.0.1:8001:128.238.77.21:3389 ns4463@128.238.77.21 -p 59990
```
As the result, vnc to the created machine will be available at:
```
http://127.0.0.1:8001/vnc_auto.html
```

8. Once you are finished, you can terminate the script running in the terminal by using **^C**    
In order to destroy or delete the VM once created, type in    
`xl destroy vm-id`    
or    
`xl destroy vm-name`    
Both the vm-id and vm-name parameters can be found by using `xl list`    

