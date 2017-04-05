Afer the user completes the registration process the next step is to activate the user. When the user enters and submits the activation code received via registered email ID, the user record is fetched from the VLAB_User table. The email ID used to register with is used to fetch the user record. 

The user record is checked to identify the user as active or inactive. If the user is not active then the activation code entered on the page is checked the user record to check if it matches. If the activation code is matching then the user is made active and an activation code is set to NULL. The user is logged in and redirected to the vital page.

Two possible cases can prevent the user from completing the activation process:
_1. The user is not active and the activation code entered does not match with entry in VLAB_User, the system will throw up a message to check the activation code. 
_2. The user is already active. The user is redirected to the login page.
_3. The user does not exist. If the user record fetch from VLAB_User is not successful.