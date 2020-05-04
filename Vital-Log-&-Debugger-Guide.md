
The purpose of this page is to guide vital developers on where the valid log locations are, and what do they contain that would help in debugging.There could be areas where the logs will differ when it comes to production and development environment especially in the webservers, as some services like postgres do not run on the same machine in production. Their paths on the respective machines, and the information they provide will be the same.

To modify the locations of logs written by webserver logic or django services, a good idea would be to checkout config.ini which might contain the log paths hardcoded.


# Development Webserver
The log locations , along with the description have been shown below.

- **vital.log**: This is located at */var/log/vital/vital.log* . This stores the important information and logs related to the vital web logic. It contains the error and debug level logs of vital. They are useful for diagnosing on the top level the exceptions thrown by the web server code.

There are logs located at */home/vital/vital2.0/log/*. The following are their descriptions and what information they contain.
- **Websockify logs**:  These display errors which are related to the websockify. Whenever issues related to vnc not being reached occurs, this is one of the places one should look at to see everything is working. The stderr log contains most of the information, the stdout log contains mostly debug information manually output. The */websockify/token_plugins.py* within the websockify service being used is the one which is used to control the parsing of redis tokens.

- **Gunicorn logs**: These are used to identify why the vital application failed to start. If you start a vital service from circusctl and it fails, the stderr are the logs you should be looking at. The log **gunicorn.stdout.log** just prints out stuff for debugging.

## Redundant log files/paths

- **/home/vital/logs/** contains logs which are no longer being updated. Hence these logs can be considered redundant and no longer being actively written to. There are a lot of logs in this location such as the nginx logs, multiple gunicorn logs with different case/spelling, domDetails logs, and most of them haven't been updated in over a year. The hypothesis is that these were used during testing, but no longer being used now. The only log which is being actively written to is the domDetails log, and the contents are similar to those which are found in gunicorn logs


# Production Webserver



