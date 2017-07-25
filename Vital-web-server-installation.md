**Currently, Vital system runs on Ubuntu 14.04 LTS**

Ensure that the installed version of Python is 2.7.x

`python --version`

**1. Install the necessary packages**

Install apache2 web server, postres, vlan, pip package management system, 

`sudo apt-get update`
`sudo apt-get install postgresql postgresql-contrib apache2 vlan python-pip`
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

Under /home/rdj259, database configuration file 'config.ini' needs to be added

**5.Create required directories to store source and log and grant access permissions to these **

`mkdir /home/rdj259/vital2.0/source`
`mkdir /home/rdj259/vital_static`




- download virtual_lab from github and create vital_static folder to serve static files
workon vital
pip install git
#install git in vital virtual enviornment
git clone https://github.com/vital2/virtual_lab.git
#clone into /rdj259/vital2.0/source/

#create folder /var/log/vital give it permissions 777

python manage.py collectstatic
#run this command in the vital virtualenv

- set execution permission for scripts folder in vital_site
chmod -R 777 scripts

- update below scripts with proper ips and correct glusterfs
listen_xen_stats.sh
sftp_account.sh
on_web_server_startup.sh	
ws_course_network_startup.sh
