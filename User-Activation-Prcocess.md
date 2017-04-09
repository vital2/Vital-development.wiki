Afer the user completes the registration process the next step is to activate the user. When the user enters and submits the activation code (received via registered email ID), the user record is fetched from the vital_vlab_user table. The registered email ID used to fetch the user record. 

The user record is checked to identify the user as active or inactive. If the user is not active then the activation code entered on the page is checked against the user record. If the activation code matches then the user is made active and an activation code is set to NULL. The user is logged in and redirected to the vital page.

Three possible cases can prevent the user from completing the activation process:
1. The user is not active and the activation code entered does not match with an entry in vital_vlab_user, the system will throw up a message to check the activation code. 
2.  The user is already active. The user is redirected to the login page.
3.  The user does not exist. If the user record fetch from vital_vlab_user is not successful.

![Flow chart](https://github.com/vital2/virtual_lab/blob/master/vital_site/blog-resources/flow_diagram_user_activation_process.png)

