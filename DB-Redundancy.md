# DB Redundancy
Installed on the boxes of DB1, DB2 and DB3:


## Install MySQL

First Install MYSQL Server

```sudo apt install Mysql-server```

Next secure the installation by running the following command and answering the prompts as desired.

```sudo mysql_secure_installation```

## Setting up Group Replication

First we have to generate the Group replication Name which will be used to join the group. To do this you first login to sql and then obtain the UUID.

``` sudo mysql -u root -p ```

``` SELECT UUID()```
 The format will be **00000000-1111-2222-3333-444444444444**

Then you exit Mysql. This is done only on server 1 and cannot be run again or it will mess up the process

Then on server one create a file called my.cnf in /etc/mysql/

```sudo vim /etc/mysql/my.cnf``` 

Then you make the file appear as it does below

```
[mysqld]

server_id=1(This will change with each box, i.e DB1 is 1 DB2 is 2 etc.) 
bind-address=0.0.0.0
gtid_mode=ON 
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "Current-Server-IP:33061"
loose-group_replication_group_seeds="Server-1-IP:33061, Server-2-IP:33061, Server-3-IP:33061"
loose-group_replication_bootstrap_group=OFF
report_host=Current-Server-IP 
```

Restart the Mysql Server

```sudo service mysql restart```

## Create a Replication User
Log into the Mysql Database

```sudo mysql -u root -p```

Then run the following commands in order to establish the User with its permissions

```SET SQL_LOG_BIN=0;
CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'EXAMPLE_PASSWORD';
GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
FLUSH PRIVILEGES;
SET SQL_LOG_BIN=1;
CHANGE MASTER TO MASTER_USER='replication_user', MASTER_PASSWORD='EXAMPLE_PASSWORD' FOR CHANNEL 'group_replication_recovery';
```
Next we will bootstrap the  group to the server. This should **ONLY BE DONE ON THE FIRST MACHINE**

## Bootstrap Group Replication on First Server

Run the following commands to bottstrap the replication group to the server.

```
SET GLOBAL group_replication_bootstrap_group=ON;
START GROUP_REPLICATION;
SET GLOBAL group_replication_bootstrap_group=OFF;
SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members;
```

The Output will look like this.

```
+--------------------------------------+-------------+--------------+
| MEMBER_ID                            | MEMBER_HOST | MEMBER_STATE |
+--------------------------------------+-------------+--------------+
| 11111111-40c4-11e9-92b4-7a4c400acda6 | 192.0.2.1   | ONLINE       |
+--------------------------------------+-------------+--------------+
```

## Other servers:
 Repeat the "Setting up Group Replication" and "Create a Replication User" Sections on the other Databases to join the group. 
