**Currently, Vital system runs on Ubuntu 14.04 LTS**

Ensure that the installed version of Python is 2.7.x

`python --version`

**1. Install the necessary packages**

Install apache2 web server, postres, vlan, pip package management system, nfs 

`sudo apt-get update`

`sudo apt-get install postgresql postgresql-contrib apache2 vlan python-pip nfs-common`

`sudo pip install -U pip setuptools`

**2. Install Virtual environment and create virtual enviornment 'vital'**

As a ROOT user run the following commands.

`sudo pip install virtualenv`

`sudo pip install virtualenvwrapper`

Add environment variable to ~/.bashrc

    export WORKON_HOME=$HOME/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh

Run below command to create new virtual environment

`mkvirtualenv env1`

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



python manage.py collectstatic
#run this command in the vital virtualenv


**7. mounting the remote file system***

Install dependencies (note: login to client and check the gluster version - server and client must match or server version should be higher)

`sudo apt-get install attr`

`sudo apt-get install glusterfs-common`

`sudo apt-get install glusterfs-client`


To mount, 2 mount options available

`mount -t glusterfs gusterfs1-dev:volume1 /mnt/vlab-datastore`

(or)

`mount -t nfs gusterfs1-dev:volume1 /mnt/vlab-datastore`

**NOTE**: For ensure the file system is mounted on reboot add entry to '/etc/fstab'.


**8. Install python modules 

`workon vital`

List of all necessary packages can be obtained from requirements.txt in virtual_lab/vital_site. **Install these into 'vital' virtual environment

NOTE: pillow installation can give trouble because of missing packages. Install below packages.

`sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk`

`sudo ln -s /usr/lib/x86_64-linux-gnu/libjpeg.so /usr/lib`


