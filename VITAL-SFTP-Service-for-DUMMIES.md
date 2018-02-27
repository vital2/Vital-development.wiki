
**Note: If the SFTP service is inaccessible from any network outside of the NYU network, please install NYU VPN and use SFTP**.    

**Some key points:**

1. SFTP account has the same password as your VITAL account and will be updated if you update the VITAL account password.

2. Ensure your machine/VM has an IP address before attempting to connecting to the SFTP server.

3. Some course networks require an external router to be turned ON first before you can access your SFTP account.

4. Every SFTP account created has a 'home' directory users can upload to or download from.


**Accessing your SFTP account from any Linux machine(including VM's)**

Open Linux terminal and use command `sftp net_id@128.238.77.36` to connect to SFTP service.


**Accessing your SFTP account from any Windows machine(including VM's)**

Open PSFTP client that is installed along with Putty. Use command `open 128.238.77.36` and enter login credentials.


**Note: You can now use `VLAB-SFTP.ENGINEERING.NYU.EDU` to reach the SFTP server (not available from within the VM).


**Some useful commands:**

1. `lls` command provides the list of directories and files on the host machine.

2. `lcd /path/` is used the current working directory of the host machine. 

3. `lpwd` gives the path of the current working directory on the host machine.

4.  Use `put file_name` and `get file_name` to upload and retrieve files respectively. 

5.  SFTP allows recursive copy if the destination directory already exists. Create a directory with the same name as that you are trying to copy. Use the recursive command.

         `sftp> mkdir Documents`

         `sftp> put -r Documents`  