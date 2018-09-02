## System Commands
###
1. __AutoStartVMs__ : This command auto starts VMs configured to auto start. This command is called by upstart job on server bootup  
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py AutoStartVMs 

1. __ForceLogoutInactiveUsers__ : This command finds sessions that were not properly shutdown and kills them. This also will shutdown any VMs and network that were attached to those sessions. This command is invoked by a cron job that runs every 1 hour. 
> Usage : sudo /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py ForceLogoutInactiveUsers  

2. __StartServerStatsCollection__ : This is a collector command that helps the SneakyLoadBalancer find the best server to start VMs on. This command runs every 5 sec to collect statistics from all the XEN servers and also updates to the *Influx DB*. This is started by the Process Manager.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py StartServerStatsCollection  

3. __UnblockAll__ : __DEPRECATED__ This command will unblock users that were blocked during the day. This will be invoked by a cron job 
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py UnblockAll

4. __CollectXenDomDetails__ : This is a collector command that helps the SneakyLoadBalancer find the best server to start VMs on. This command runs every 5 sec to collect *Xen Dom Details* including the student and VM information from all the XEN servers updating it the i*Influx DB Table* xen_dom_details. This is started by the Process Manager.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py CollectXenDomDetails

5. __ZmqSlave__ : This command starts the ZMQ Slave for monitoring VM Shutdowns. Performs operations on the network and vm_confg tables in the DB. This is started by the Process Manager creating 5 threads.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py ZmqSlave

###
## Support Commands
1. __AddNotificationMessage__ : This command allows the admin to set a notification message on vital website for all users.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py AddNotificationMessage -m "Sample message.."   
> __-m / --message : message to publish__

2. __DeleteNotificationMessage__ : This command allows the admin to remove the notification message on vital website.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py DeleteNotificationMessage

3. __EmailCommonNotification__ : This command allows the admin to send common notification email to all users of the vital.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py EmailCommonNotification -s "Test Subject" -b "Test body"  
> __-s / --subject : Subject of email to be sent__  
> __-b / --body : Body of the email to be sent__

4. __ResetCourse__ : This commands resets the course sepecified
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py ResetCourse \<\<Course number as from the DB Table vital_courses\>\>

5. __RemoveCourse__ : This commands removes the course sepecified cleaning the qcow files and the network entries.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py RemoveCourse \<\<Course number as from the DB Table vital_courses\>\>

6. __RemoveOldVitalUsers__ : This commands deletes all users from the *Database* older than two years.
> Usage : /home/vital/.virtualenvs/vital/bin/python /home/vital/vital2.0/source/virtual_lab/vital_site/manage.py RemoveOldVitalUsers

7. __ResetActivationCode__ : This command resets the activation code for a user and sends mail to the user.  
TBD

8. __ResetStudentEnvironment__: This command resets the student environment. Cleans the VM and networks for any student from all Xen servers, kills vnc and sessions  