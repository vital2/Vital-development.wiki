The ___Vital platform___ provides students a private cloud of virtual machines to have a hands-on experience of topics covered in class. Vital will act as a single hands-on platform for multiple courses. Vital can be accessed at [https://vital.engineering.nyu.edu/login](https://vital.engineering.nyu.edu/login)

__Remember to always shutdown your VMs and logoff from Vital after you are done with the assignment/task. Do not leave the VMs running!!__

_Courses currently supported_  
1. Network Security (CS GY6823)
2. Programming Languages (CS GY3373)
3. Computer Networks (CS GY 6843)
4. Computer Architecture (CS GY 6133)
5. Compiler Design (CS 6513)
6. Design and Implementation of Programming Languages (CS UY3314)
7. Operating Systems (CS UY3224)
8. Penetration Testing (CS 9855)
9. Parallel and Distributed Systems (CS UY3254)
10. Penn Testing (CS 6823)
11. UNIX Systems Programming (CS UY3393)
12. HS Cyber Program (HS CP 0001)
***
***Supported browser versions*** 

_Windows OS:_
* Firefox - 68.80esr and above (Preferably 76.0.1 and above)
* Chrome - Version 83.0.4103 and above
* Microsoft Edge - 40.15063 and above

_Ubuntu OS:_
* Firefox - 68.8.0esr and above (Preferably 76.0.1 and above)
* Google Chrome - Version 83.0.4103 and above

_Mac OS:_
* Firefox - 68.8.0esr (Preferably 76.0.1 and above)
* Google Chrome - Version 83.0.4103 and above
* Safari - Version 13.1 or higher
* Microsoft Edge - Versions 44.18362 or 81.0.416

***
***Vital Home Page***  

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/login.png" width="600">  

This is the landing page for Vital website. Students can either  
1. "Sign up for new account" - Register with Vital  
2. "Login" - Sign in to Vital if you already have an account  
3. "Can't access account?" - Reset forgotten user password

***

***Registering with Vital***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/registration.png" width="600">

Registering with Vital is a one time process. Once registered, students can use the same user account to enroll to other courses on the platform. The email id that is being used to register to the platform needs to be that of an organization registered with Vital (nyu.edu email is registered with vital). Make sure that the details (including the email) being entered are accurate since this information is used for activating the user. Once the details are submitted, a unique activation code is generated for each user and is sent to the given email address.

***

***Activating the user***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/activation.png" width="600">

The activation code sent to the email address needs to be submitted here to complete activation of the user. Once the user is activated, he/she can start enrolling for courses on the system. On successful activation, the system generates an sftp account and sends a "welcome" email with other details like SFTP.

***

***Logged in user (Landing Page)***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/landing.png" width="600">

After login/activation , user is re-directed to a landing page where all registered courses of the user will be listed. The user can add or remove courses from this section

***

***Enrolling for the course***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/course_reg.png" width="600">

A course registration code will be provided to the student by the instructor. This has to be used to register to the specific course.

***

***After course enrollment***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/course_added_tbr.png" width="600">

After the course is successfully added, it appears on the Registered Courses Section. Once the course is complete, students can choose to de-register from the course to keep their profile clutter free. However, it should be noted that de-registering from the course deletes all user data from the VMs and **cannot be recovered**. The VMs and the private cloud created for the user will also be removed from the system. Registering back to the course will give you a new private cloud and new virtual machines. Registration to courses is also restricted by number of students as advised by the instructor - In the case where you cannot register to the course dues to capacity errors, contact your instructor and Vital admins. 

More courses can also be added by following the same above step.

***

***Accessing Course VMs***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/course_landing.png" width="600">

On clicking the required course from the Registered Courses section, the user can see all VMs allocated for that particular course. The VMs are listed with names specified by the course author. The green line below the VM indicates that the VM is started. Where as the red line indicates that the VM is stopped. Use **course manual** provided by the instructor to access and use these VMs.

***

***Starting a VM***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/vm1.png" width="600">

On hovering above the listed VMs, the user will get options to start/stop, view console and rebase each VM.
Clicking on the green power on button will start the VM and required networks.

***

***Stopping a VM***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/vm2.png" width="600">

Clicking on the red power off button will stop the VM and connected networks.


***

***Viewing a VM***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/vm2.png" width="600">

Clicking on the black console button will give you access to the VM.

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/vm_console.png" width="600">

***

***Rebasing a VM***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/vm2.png" width="600">

Clicking on the blue rebase button will rebase the selected VM to its initial state. However, note that all the data stored in that particular VM will be lost and **cannot be recovered**.

***

***Reset password***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/reset_pass1.png" width="600">

Once user is logged in, he can change his/her own password by clicking the Reset Password on the top menu. The password reset will happen not just with the vital system, but also with SFTP account making it easier to remember just one password. 

***

***Can't access account?***

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/reset_pass2.png" width="600">

If the user has forgotten his/her password, they can use the Can't access account? link on the home page to reset the password. The system will send a unique activation code/link to the email address registered to reset the forgotten password. Similar to resetting password, password is updated both on vital and sftp accounts.

***

***Accessing SFTP***  

On successful activation of account on vital, the user will receive a welcome mail with sftp details specified. __As mentioned earlier, the sftp password will be same as the vital account password.__ User needs to be logged into the NYU Network (either On Campus Network or via NYU VPN) to access the SFTP Server.

Format `sftp sftp_user_account@sftp_server_host`   
Example `sftp jd1234@<<SFTP IP ADDRESS>>`  # check your mail for the IP Address

#### NOTE:
If you encounter an error which is seen as below please proceed to remove the known_hosts file in your ~/.ssh directory with commands as described and try accessing again.

<img src="https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/SFTP_Issue.png" width="600">  

```
cd ~
rm -f .ssh/known_hosts
```

***

***What should you do in case of error ?***  

For queries regarding to assignments and class work, please contact concerned TAs only. 

For errors on the vital platform, please raise a bug on [NYU Bugzilla](https://bugzilla.poly.edu). It would be easier for us to find cause of issue if you give us the steps you performed to receive the error, screenshot of the error and the time at which the error had happened.

 