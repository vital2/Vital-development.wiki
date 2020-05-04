
The purpose of this page is to guide vital developers on where the valid log locations are, and what do they contain that would help in debugging.There could be areas where the logs will differ when it comes to production and development environment especially in the webservers, as some services like postgres do not run on the same machine in production. Their paths on the respective machines, and the information they provide will be the same.


# Modifying the log locations

- To modify the locations of logs written by webserver logic or django services, a good idea would be to checkout config.ini which might contain the log paths hardcoded. The config.ini currently points to an absolute path which exists at **/home/vital/config.ini** which is referred to by the webserver code.

- Modifying services managed by circusctl. The log locations can be controlled by altering the config file present in ***/etc/circus/conf.d/vital.ini***

# Development Webserver
The log locations , along with the description have been shown below.

- **vital.log**: This is located at */var/log/vital/vital.log* . This stores the important information and logs related to the vital web logic. It contains the error and debug level logs of vital. They are useful for diagnosing on the top level the exceptions thrown by the web server code.

- **Vital authoring.log**: This stores some error messages , but the purpose has to be investigated, as these seem to be not updated frequently.

- **nginx.log**: The valid location of these logs is ***/var/log/nginx/***. The logs are useful for looking into situations where the vital service is running as expected, but the nginx is not able to reach the path URL or you are getting gateway errors or other unexpected HTTP redirects or error codes. It has error and access logs for identifying error and debug level events respectively. The nginx.error.log specifies errors related to the incorrect parsing of nginx config files, while the nginx.error is for semantic/functional error related to nginx.

- **kern.log**: For kernel level errors and messages. Issues related to this can also be uncovered by using the "dmesg" command.

- **auth.log** This is located at ***/var/log/auth.log*** used for monitoring who logged into the web server, and when. It also specifies the sudo and other authentication/escalation commands being performed on the Linux machine. 

- *Redis Logs*: These log files are located at ***/var/log/redis/redis-server.log***, and contain information the redis service being started and stopped.

There are logs located at */home/vital/vital2.0/log/*. The following are their descriptions and what information they contain.
- **Websockify logs**:  These display errors which are related to the websockify. Whenever issues related to vnc not being reached occurs, this is one of the places one should look at to see everything is working. The stderr log contains most of the information, the stdout log contains mostly debug information manually output. The */websockify/token_plugins.py* within the websockify service being used is the one which is used to control the parsing of redis tokens.

- **Gunicorn logs**: These are used to identify why the vital application failed to start. If you start a vital service from circusctl and it fails, the stderr are the logs you should be looking at. The log **gunicorn.stdout.log** just prints out stuff for debugging.

- **forceLogoutUsers**: The logs for this service identify the diagnosis for the service by the same name which ensures that users are being logged out periodically. **This has a massive error count being logged from 43 periodically, which suggests something is not functioning properly and needs to be looked into.**

The following (valid) logs are present in the */home/vital/logs*. The redundant logs present here have been discussed int the subsequent "Logging Issues" section. These are controlled by the circusctl config file as mentioned in the **"Modifying Logs"** section.

- **xenstats.log**: These are the logs for the *ServerStatsCollection* service useful for diagnosing it if not working as expected.
- **domDetails.log**: These logs are for the service *CollectXenDomDetails*, and can be used to diagnose the same.




## Logging issues and Action items

- **Due to inconsistencies in the cirucs config file located at */etc/circus/conf.d/vital.ini*, the log files appear to be present for some of the services in /home/vital/logs and some services for /home/vital/vital2.0/log.** . This is not a feasible scenario, and these logs should be coalesced into one place and kept there. The circus config file must be later committed to the config repo for maintaining that change.

- The services not managed by circus have some log files present in /home/vital/logs. One of the examples is the nginx service. The nginx logs present in this path have not been modified recently.

- All the logs related to apache are redundant and have to be removed as well. A lot of logs related to docker exist on the machine, and some of these might be from containers no longer being used. 

- It must be made sure that all the logs are being actively rotated.

# Production Webserver



