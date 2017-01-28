This guide explains the private cloud infrastructure which is setup for Programming Languages labs. This entire private cloud is set up on the Vital platform and each student gets the exact same replica.

***

***Network Description***  

Each student is assigned a VM with a dedicated network segment. This configuration will be used throughout the class.

***

***Virtual Machines***

1. Ubuntu – Basic Linux machine with compiler (gcc) and other tools installed for class.  
Username : student  
Password : student 

***

***Basic Exercises***  


___EXERCISE 1: Start and Stop Ubuntu Machine___  
Start and stop the Ubuntu machine. Make sure you understand the difference between closing the VNC session and shutting down the machine.  

Linux  
Start up your Linux machine. Login (uid/pwd: student/student), and type ”time cat” at the command line. Close the browser completely. Then, relogin to VITAL and re-establish your VNC session. Now, press the CTRL and ’c’ keys at the same time to stop the process. The ”real” time should display the amount of time it took you to relogin. You may now shutdown the VM properly.   