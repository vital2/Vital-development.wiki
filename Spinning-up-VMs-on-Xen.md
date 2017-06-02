This wiki can help you spin up a VM directly on Xen, without registering for a course. Before starting, the img file and the conf file needs to be configured and ready. 

1. create the virtual machine using the command    
`xl create conf-file`    
For example, to create a metasploitable2 VM    
<img src

2. you can check if the created virtual machine is running by using `xl list`    
<img src 
You need to note down the ID that is assigned to the VM you created from that list. 

3. Once you have the VM ID, you need to run the following command to know on which vnc port is it being transmitted    
`xenstore-read /local/domain/vm-id/console/vnc-port`    
Replace the vm-id with the ID noted in the previous step and a port number value will be returned. 

4. Now, go back to the web server and launch a noVNC script to listen on that port and start receiving. For this, we need to run    
`sh /var/www/interim/noVNC/utils/launch.sh --listen vm-port --vnc vlab-dev-xen1:vm-port`    
Here replace vm-port with the port number noted in the previous step.

5. once you have successfully launched the script, navigate to correct url and port number in your browser. For the above example, the url is  _vital-dev2.poly.edu:5900/vital/_
A simple HTML page would be displayed on the screen.  
<img src
click on vnc auto.html and you should be redirected to your VM console.

6. Once you are finished, you can terminate the script running in the terminal by using ^C
In order to destroy or delete the VM once created, type in    
`xl destroy vm-id`    
or    
`xl destroy vm-name`    
Both the vm-id and vm-name parameters can be found by using `xl list`