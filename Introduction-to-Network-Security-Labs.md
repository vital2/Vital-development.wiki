This guide explains the private cloud infrastructure which is setup for Network Security labs. This entire private cloud is set up on the Vital platform and each student gets the exact same replica.

***

***Network Diagram***  

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/network_diagram.png" width="600">  

Each student is assigned seven VMs and two dedicated network segments. This configuration will be used throughout the class, although not all VMs will be used for all labs. Above is the network map of the various systems and how they are connected.

***

***Virtual Machines***

1. External Router (Ext-Router) - External router needed to access network resources not on the student network (ie, other VITAL servers). This machine also provides DHCP and DNS for the student network and should be started first if networking is needed on the student network.  
Username : root  
Password : badpassword  

2. Internal Router (Int-Router) – Internal router needed to access the Internal Machine to/from the student network.  
Username : root  
Password : badpassword

3. Internal Machine (Int-Linux) – Internal machine running SSH, HTTP, and Telnet services. This machine is behind the Internal Router (Int-Router) and can not access the network unless that machine is also started.  
Username : root  
Password : badpassword  

4. BackTrack5 (BT5) - BackTrack is a Linux-based penetration testing platform that aids security professionals
in the ability to perform assessments in a purely native environment dedicated to hacking. For more information, visit http://www.backtrack-linux.org.  
Username : root  
Password : toor  

5. Linux (Linux-Student) – Basic Linux machine with compiler (gcc) and other tools installed for class.  
Username : student  
Password : badpassword 
The root password is also badpassword  

6. Win XP (WinXP) – Basic Windows XP machine with various application installed for class.  
Username : poly  
Password : [BLANK PASSWORD]  

7. DVL (dvl) - Basic Debian machine with various application installed for class.  
Username : root  
Password : toor  

***

***Basic Exercises***  


___EXERCISE 1: Start and Stop a Linux and Windows Machine___  
Start and stop the Linux and Windows XP machine. Make sure you understand the difference between closing the VNC session and shutting down the machine.  

Windows  
Start up the Windows XP machine and begin a game of Minesweeper. Note your time and close the browser completely. Then, relogin to VITAL and re-establish your VNC session. Verify your time has increased (and finish your game using this hint: http://www.tunexp.com/tips/work_with_multimedia/how_to_cheat_at_minesweeper/). You may now shutdown the VM properly.  

Linux  
Start up your Linux machine. Login (uid/pwd: root/badpassword), and type ”time cat” at the command line. Close the browser completely. Then, relogin to VITAL and re-establish your VNC session. Now, press the CTRL and ’c’ keys at the same time to stop the process. The ”real” time should display the amount of time it took you to relogin. You may now shutdown the VM properly.   


___EXERCISE 2: Learn Basic OS Commands___   
If you are unfamiliar with Linux, here are a few tutorial to review:   
http://www.ee.surrey.ac.uk/Teaching/Unix/   
http://www.linux.org/lessons/beginner/toc.html   
http://tldp.org/LDP/gs/node5.html   
You can also find out about specific command by typing ”man COMMAND NAME” from the command prompt.   

You will also have to be comfortable with Windows XP including networking. If you are not already, review the following:   
http://www.baycongroup.com/windows_xp/index.htm   
http://www.computerhope.com/overview.htm   
http://www.networktutorials.info/windows_networking.html   


___EXERCISE 3: Text Editor___   
For Windows, I will assume everyone already knows how to use Notepad and/or Wordpad. If not, now is the time to figure them out.   
For Linux, if you are already familiar with the vi, or nano, text editors, you can skip this exercise. If not, I recommend nano and reading this tutorial: http://www.debianadmin.com/nano-editor-tutorials.html.   


___EXERCISE 4: Upload/Download File to/from VM___   
Since VITAL is a closed network environment, you will not be able to upload/download files to/from your VM. In order to transfer files, you must first transfer the file to the SFTP server.Your SFTP account information (different from your VITAL account information) is provided in your registration email.   

For this exercise, power up your External Router, login and create a small text file. Now use the ’sftp’ command to transfer the file up to the SFTP server. Next, download the file from the SFTP server to the Windows XP machine using the PUTTY SFTP client on the desktop. Note, the External Router will need to be powered on for the Windows XP machine to access the network properly. Once the file has been downloaded to the Windows XP machine,
modify the file in some small way. Afterwards, upload the file back to the SFTP, and download the file to your PC. If you do not already have a SFTP client, I recommend Filezilla (http://filezilla-project.org/).   


___EXERCISE 5: Screenshots___   
Your assignments will often require you to submit some screen output from your VM. For this assignment, simply show that you can take a screen shot from your PC to include two VMs which have been started.
