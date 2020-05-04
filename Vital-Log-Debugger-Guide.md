
The purpose of this page is to guide vital developers on where the valid log locations are, and what do they contain that would help in debugging.There could be areas where the logs will differ when it comes to production and development environment especially in the webservers, as some services like postgres do not run on the same machine in production. Their locations on the respective machines, and the information they provide will be the same.

## Webserver
The log locations , along with the description have been shown below.

- **vital.log**: This is located at */var/log/vital/vital.log* . This stores the important information and logs related to the vital web logic. It contains the error and debug level logs of vital. They are useful for diagnosing on the top level the exceptions thrown by the web server code.



