**Currently, Vital system runs on Ubuntu 14.04 LTS**

Ensure that the installed version of Python is 2.7.x

    python --version

**1. Install the necessary packages**

Install apache2 web server, Postgres, vlan, pip package management system, nfs 

    sudo apt-get update
    sudo apt-get install postgresql postgresql-contrib apache2 libapache2-mod-php vlan python-pip nfs-common git
    sudo pip install -U pip setuptools

**2. Install Virtual environment and create virtual enviornment 'vital'**

As a ROOT user run the following commands.

    sudo pip install virtualenv virtualenvwrapper

Add environment variable to ~/.bashrc

    export WORKON_HOME=$HOME/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh

Run below command to create a new virtual environment

    mkvirtualenv vital

Next, reload the profile

    source ~/.bash_profile

**3. Install mod_wsgi on apache server**

mod_wsgi is a simple and easy to set up tool that serves python web apps from Apache server.

    sudo apt-get install apache2.2-common apache2-mpm-prefork apache2-utils libexpat1 ssl-cert libapache2-mod-wsgi

**4. Setup virtual hosts to support Django application**

Create user vital and make directory vital2.0

    adduser vital
    mkdir /home/vital/vital2.0

**5. Under /home/vital, database configuration file 'config.ini' needs to be added**

**6. Create required directories to store source and log and grant READ & WRITE permissions to these**

    mkdir /home/vital/vital2.0/source
    mkdir /home/vital/vital_static
    mkdir /var/log/vital

**7. Download virtual_lab code from GitHub and create the vital_static folder to serve static files**

Activate the vital virtual environment and Download and place source code under '/home/vital/vital2.0/source' 

    workon vital
    git clone https://github.com/vital2/virtual_lab.git

Set read+write+execution permission for scripts folder and the 5 scripts in vital_site

Update below scripts with correct IP's of the servers

listen_xen_stats.sh sftp_account.sh on_web_server_startup.sh ws_course_network_startup.sh collect_dom_details.sh

**8. mounting the remote file system at '/mnt/vlab-datastore'**

Install dependencies (note: log in to the client and check the gluster version - server and client must match or server version should be higher)

    sudo apt-get install attr glusterfs-common glusterfs-client

To mount, 2 mount options available

    mount -t glusterfs gusterfs1-dev:volume1 /mnt/vlab-datastore

(or)

    mount -t nfs gusterfs1-dev:volume1 /mnt/vlab-datastore

**NOTE**: For ensure the file system is mounted on reboot add an entry to '/etc/fstab'.

**9. Install python modules**

    workon vital

List of all necessary packages can be obtained from requirements.txt in virtual_lab/vital_site. **Install these into 'vital' virtual environment

NOTE: pillow installation can give trouble because of missing packages. Install below packages.

    sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
    sudo ln -s /usr/lib/x86_64-linux-gnu/libjpeg.so /usr/lib

**10. Update /etc/postgresql/9.3/main/postgresql.conf file on the database server (localhost or otherwise) for listen_addresses (host ip config) and /etc/postgresql/9.3/main/pg_hba.conf for specify access**

**11. Create symlinks in the /home directory**

vlab_scp -> /mnt/vlab-datastore/vlab_scp

OS_images -> /mnt/vlab-datastore/OS_images

vmdsk -> /mnt/vlab-datastore/vmdsk

**12. Enable and start Postgres from the systemd commands**

    sudo systemctl restart postgresql.service
    sudo systemctl status postgresql.service

**13. Restart apache2 using systemctl**

    sudo systemctl restart apache2.service
    sudo systemctl status apache2.service

**14. Add jobs to cron under '/etc/init.d'**

**15. Create and enbale upstart jobs:**

**16. Enable root passwordless access to Xen servers**

Log in as the root user, generate an ssh id and copy the id to the /root/.ssh/authorized_keys file in the Xen Servers.

**17. Update sudoers file to give apache2 access to run SFTP management command as root**

     sudo visudo

**18. Add entry for auto kill VM's**

    sudo crontab -e

**19. Update cron under '/etc/init.d'**

**20. Preparing database for vital system**

Under directory run below command in vital virtualenv

    python manage.py collectstatic

On the database server create a new user postgres.

    sudo -u postgres psql

Set password for this user (This should match the password provided in the config.ini file)

    \password

Create a database first and exit.

    create database vital_db;
    exit postgres

**21. Provide read+write+execute permissions to the directory '/home/vital/vital2.0/'**

**22. navigate to directory '/home/vital/vital2.0/source/virtual_lab/vital_site/' and run commands to build database tables.**

    python manage.py makemigrations
    python manage.py migrate

**23. Install noVNC and SPICE clients**

Log in root user and navigate to the directory /var/www/ and git clone noVNC and SPICE clients into the folder.

    sudo -i
    cd /var/www/
    git clone https://github.com/novnc/noVNC.git
    mkdir spice
    git clone https://github.com/eyeos/spice-web-client.git

Create/Copy a launch_spice.sh file to trigger the spice client.

**24. Apache files need to be prepared for hosting the site '/etc/apache2/sites-enabled' &'etc/apache2/sites-available'**

**25. Finally, restart Apache2, Postgres and run the upstart jobs**

On Vital Machines

    sudo systemctl restart vital_listen_xen_stats.service
    sudo systemctl restart vital_collect_dom_details.service
    sudo systemctl restart vital_on_server_start.service
    sudo systemctl restart vital_autostart_resources.service

On XEN Servers

    sudo systemctl restart vital_xen_api` (on xen machine)

**26. Add users to /etc/ssh/sshd_config to enable ssh access to the system**

**27. Install busybox**