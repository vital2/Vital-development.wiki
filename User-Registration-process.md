**Default User Registration**

The first thing a fresh user needs to do on vital is to create an account and that is done via the Register form on vital. The landing page for any user is the login page by default. When a new user clicks on the 'sign up for a new account' hyperlink, he is redirected to the URL **'users/register/'** which calls the register method from the **security_views.py** file, which in turn, renders the user_regitration.html page. This is a simple GET request from the user.

In Django, the views.py file can tell you the URLs to which users are being redirected to and the urls.py file can tell the functions that are being called from the views.py file. You can understand and set the user flow easily using these two python files. 

Once the user enters all the details and hits submit, the data from the registration form goes to the URL **'users/register/'** since this is a POST request. This means the register function is called again and the form is validated in the following way.

1. First Django tries to fetch the email id that is entered by the user in the form, from the database. If it finds a match, it means that the user already exists and an appropriate error message is displayed. 

2. If no match for the email id is found, it strips off the part after '@' and then checks if that extension is valid or can be allowed to be used. The Vital database has a table called **allowed_organizations** which keeps a list of all the allowed extensions for a particular organization. This step makes sure that students do not register using their personal email ids. 
If no match for the extension is found in the database then an appropriate error message is displayed. 

3. Once the email id is validated then an activation code is emailed to the user and the corresponding SFTP account is created.

Every new user is registered as a normal user by default. This means that the values for the columns like is_faculty, is_staff and is_admin in the **VLAB_user table** are automatically set to False. 

**SFTP account creation**

An SFTP account for the student is created right when he registers. As soon as all the relevant details are received via the Registration form, an SFTP username and password is set using those details. This information is then fed into a shell script which in turn establishes a remote connection with the SFTP server and creates the respective user account. The credentials of this new SFTP account are emailed to the user after the corresponding vital account is activated. 


