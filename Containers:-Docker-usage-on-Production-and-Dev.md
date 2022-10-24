> the information below was recorded as on October-2021 as per information provided by @Nikolai: An overview of the currently running containers on both prod and dev


### PRODUCTION
Containers are stored on ***vlab_server (128.238.77.8 \ 128.238.77.36)***:

#### SFTP:

- Attached to port 22 (that’s why to ssh into vlab_server itself, we need to use port 59990)
- Has access to files in  `/root/sftp-container/` to get our management scripts and store users’ data backup. 
- **CRITICAL** - if this container is down, vital will not work


#### ZMQ master
- Attached to ports 5000, 5001
- ** CRITICAL ** - if this container is down, vital will not work


#### Postgres (was configured by the previous generations):
- Attached to port 5432
- Stored data backup in /var/lib/docker/volumes/pgdata/_data
- **CRITICAL** - if this container is down, vital will not work


#### Influx 1.8:
- Attached to port 8086
- Is **NOT critical** - if this container is down, vital will keep running


#### Grafana  5.4.3:
- Attached to port 3000
- Is **NOT critical** - if this container is down, vital will keep running

<br>

### DEVELOPMENT
Containers are stored on ***vital_dev (128.238.77.20)***:

#### Postgres:
- Attached to port 5432
- Data backups in /root/vital_docker/docker/postgres-data
- Is empty at the moment


#### Influx:
- Attached to port 8086

#### Redis:
- Attached to port 6379

#### NoVNC client:
- provides remote desktop client for users to run in their browser 

#### ZMQ master:
- Attached to ports 5000, 5001


<br>

***

<br>

#### Services that we can deploy as containers:

- Postgres - we use it as a primary database
- Influx - stores usage information to be presented in Grafana; is hardcoded in many places in code, so we really need to keep it running or everything will crash
- SFTP - with slight modifications, in our repository
- Redis - used to store VNC tokens
- NoVNC client - provides remote desktop client for users to run in their browser
- ZMQ master - Passes signals from shut down VMs to zmqslave

#### Other services that can be deployed on containers - Currently prefer to run as services:

- ZMQ slave - Passes signals from shut down VMs to zmqslave, It then removes shutdown VMs from database so that the vital UI reflects that they are closed
- Collect Xen Usage - for load balancing
- Collect Xen dom details - for Grafana to visualize usage data/ metrics
- Force logout - periodically logs out inactive users


