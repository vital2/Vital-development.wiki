## Environment Setup : Influx DB

Influx DB s used to collect timeseries data stats fro monitoring and visualization with grafana.

### Installation
1. Use this only if you know what you are doing. Doing this in development environment is OK. Check before running this in production.        
`sudo apt-get update`  

2.The below code installs and starts the database server    
`sudo apt-get install influxdb`

### Server setup
To see the current configuration, just run the influxDB config command. The default configuration looks like this after installation.    
`influxd config`

You aren't required to change any default configuations you can leave as is. Bit if you feel a require ment to do so you can run    
`sudo nano /etc/influxdb/influxdb.conf`

Start and enable the influs databes using
```
sudo systemctl start influxdb    
sudo systemctl enable influxdb  
```  

### Start InfluxDB Shell

You will need to create some databases inorder for vital to dump the datapoints at.    
To interact with the database you can login to the shell prompt using the command `influx`  

1. Create databases
```
CREATE DATABASE "xen_stats"
CREATE DATABASE "xen_dom_stats"
```
2. Update retention policies on the databases
```
CREATE RETENTION POLICY "two_days" ON "xen_stats" DURATION 2d REPLICATION 1 DEFAULT
CREATE RETENTION POLICY "a_year" ON "xen_stats" DURATION 52w REPLICATION 1
CREATE RETENTION POLICY "a_day" ON "xen_dom_stats" DURATION 1d REPLICATION 1 DEFAULT
```
You can check the retention polices by using the command    

`SHOW RETENTION POLICIES ON "xen_stats"`

3. Create continuous queries on the databases.
```
CREATE CONTINUOUS QUERY "cq_30m_utilization" ON "xen_stats" BEGIN SELECT mean("utilization") AS "mean_utilization" INTO "a_year"."downsampled_utilization" FROM "xen_stats" GROUP BY time(30m), * END
CREATE CONTINUOUS QUERY "cq_30m_used_memory" ON "xen_stats" BEGIN SELECT mean("used_memory") AS "mean_used_memory" INTO "a_year"."downsampled_used_memory" FROM "xen_stats" GROUP BY time(30m), * END
CREATE CONTINUOUS QUERY "cq_30m_no_of_courses" ON "xen_stats" BEGIN SELECT max("no_of_courses") AS "max_no_of_courses" INTO "a_year"."downsampled_no_of_courses" FROM "xen_stats" GROUP BY time(30m), * END
CREATE CONTINUOUS QUERY "cq_30m_no_of_students" ON "xen_stats" BEGIN SELECT max("no_of_students") AS "max_no_of_students" INTO "a_year"."downsampled_no_of_students" FROM "xen_stats" GROUP BY time(30m), * END
CREATE CONTINUOUS QUERY "cq_30m_no_of_vms" ON "xen_stats" BEGIN SELECT max("no_of_vms") AS "max_no_of_vms" INTO "a_year"."downsampled_no_of_vms" FROM "xen_stats" GROUP BY time(30m), * END
```
4. Selct queries on the databases can be run as (be mindful that selecting as such will dump all the datapoints on your screen whcih can be huge)
```
use xen_stats
show measurements
select * from "xen_stats"."a_year"."no_of_courses"
```