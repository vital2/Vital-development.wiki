**Currently, Vital system runs on Ubuntu 14.04 LTS**

Ensure that the installed version of Python is 2.7.x

`python --version`

**1. Install the necessary packages**

Install apache2 web server, postres, vlan, pip package management system, nfs 

`sudo apt-get update`

`sudo apt-get install postgresql postgresql-contrib apache2 vlan python-pip nfs-common`

`sudo pip install -U pip setuptools`

`sudo apt install libapache2-mod-php`

**2. Install Virtual environment and create virtual enviornment 'vital'**

As a ROOT user run the following commands.

`sudo pip install virtualenv`

`sudo pip install virtualenvwrapper`

Add environment variable to ~/.bashrc

    export WORKON_HOME=$HOME/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh

Run below command to create new virtual environment

`mkvirtualenv vital`

Next, reload the profile

`source ~/.bash_profile`

**3. Install mod_wsgi on apache server**

mod_wsgi is a simple and easy to setup tool that serves python web apps from Apache server.

`sudo apt-get install apache2.2-common apache2-mpm-prefork apache2-utils libexpat1 ssl-cert`

`sudo apt-get install libapache2-mod-wsgi`


**4. Setup virtual hosts to support django application**

Create user rdj259  and make directory vital2.0

`adduser rdj259`

`mkdir /home/rdj259/vital2.0`

**5. Under /home/rdj259, database configuration file 'config.ini' needs to be added**

**6. Create required directories to store source and log and grant READ & WRITE permissions to these**

`mkdir /home/rdj259/vital2.0/source`

`mkdir /home/rdj259/vital_static`

`mkdir /var/log/vital` 

**7. Download virtual_lab code from GitHub and create vital_static folder to serve static files**

Install git in the vital virtual environment

`workon vital`

`pip install git`

Download and place source code under '/home/rdj259/vital2.0/source' 

`git clone https://github.com/vital2/virtual_lab.git`

Set read+write+execution permission for scripts folder and the 4 scripts in vital_site

Update below scripts with correct IP's of the servers

listen_xen_stats.sh sftp_account.sh on_web_server_startup.sh ws_course_network_startup.sh

**8. mounting the remote file system at '/mnt/vlab-datastore'**

Install dependencies (note: login to client and check the gluster version - server and client must match or server version should be higher)

`sudo apt-get install attr`

`sudo apt-get install glusterfs-common`

`sudo apt-get install glusterfs-client`


To mount, 2 mount options available

`mount -t glusterfs gusterfs1-dev:volume1 /mnt/vlab-datastore`

(or)

`mount -t nfs gusterfs1-dev:volume1 /mnt/vlab-datastore`

**NOTE**: For ensure the file system is mounted on reboot add entry to '/etc/fstab'.


**9. Install python modules**

`workon vital`

List of all necessary packages can be obtained from requirements.txt in virtual_lab/vital_site. **Install these into 'vital' virtual environment

NOTE: pillow installation can give trouble because of missing packages. Install below packages.

`sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk`

`sudo ln -s /usr/lib/x86_64-linux-gnu/libjpeg.so /usr/lib`

**10. update /etc/postgresql/9.3/main/postgresql.conf file for listen_addresses (host ip config) and /etc/postgresql/9.3/main/pg_hba.conf for specify access**

**11. Create symlinks in the /home directory**

vlab_scp -> /mnt/vlab-datastore/vlab_scp

OS_images -> /mnt/vlab-datastore/OS_images

vmdsk -> /mnt/vlab-datastore/vmdsk

**12. Update '/usr/share/postgresql-common/init.d-functions' to emit postgres-started event**

**13. Update '/etc/init.d/apache2' to emit apache2 started and stopped events**

**14. Add jobs to cron under '/etc/init.d'**

**15. Create upstart jobs:**
 
/etc/init/vital_listen_xen_stats.conf

/etc/init/vital_on_server_start.conf

/etc/init/vital_autostart_resources.conf

**16. Enable root passwordless access to Xen servers**

**17. Update sudoers file to give apache2 access to run SFTP management command as root**

`sudo visudo`

**18. Add entry for auto kill VM's**

`sudo crontab -e`

**19. Update cron under '/etc/init.d'**

**20. Preparing database for vital system**

Under directory run below command in vital virtualenv

`python manage.py collectstatic`

Create a new user postgres.

`sudo -u postgres psql`

Set password for this user (This should match the password provided in the config.ini file)

`\password`

Create a database first and exit.

`create database vital_db;`

`exit postgres`

**21. Provide read+write+execute permissions to the directory '/home/rdj259/vital2.0/'**

**22. navigate to directory '/home/rdj359/vital2.0/source/virtual_lab/vital_site/' and run commands to build database tables.**

`python manage.py makemigrations`

`python manage.py migrate`

**23. Populate /var/www/interim/**

**24. Apache files need to be prepared for hosting the site '/etc/apache2/sites-enabled' &'etc/apache2/sites-available'**

**25. Finally, restart Apache2, postgres and run the upstart jobs**

`/etc/init.d/postgresql restart`

`/etc/init.d/apache2 restart`

`sudo start /etc/init/vital_listen_xen_stats` (on vital machine)

`sudo start /etc/init/vital_xen_api` (on xen machine)

**26. Add users to /etc/ssh/sshd_config to enable ssh access to the system**

**27. Install busybox**