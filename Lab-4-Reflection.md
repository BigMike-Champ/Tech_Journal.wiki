# Lab 4 Reflection:
## Timeline:

### 10/4
* Networked DB1, DB2 and DB3
* Installed Mysql and Keepalived for future use
* Researched how to cluster a Mysql DB group

### 10/8
* Started to setup DB cluster Master-Slave Config
* Did not accomplish what was intended
* Had to restart
### 10/10
* Started to setup DB clustering, Got it connected but not replicating
* Restarted
### 10/13
* Finally got the Replication to work
* Setup and Configured Keepalived on DB boxes
* Started to work on setting up redundant wordpress.
### 10/15
* Got wordpress setup
### 10/22
* Fixed and connected Wordpress


## Interesting Things:
The concept of having the database being redundant and not linking wordpress in any other way was interesting to me. However the issue I found was with getting the two to communicate and that required some research into SELINUX.

