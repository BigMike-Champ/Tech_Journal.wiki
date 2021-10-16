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


## Interesting Things:

## Issues:


## Availability and Redundancy Security Reflection:
Here are 3 problems in the architecture:

1. HTTP traffic is not encrypted or secured

Solution: Implement a Self Signed Cert to protect the traffic. This will utilize and allow for the Usage of Https between communications to the internal web pages and deployments.

2. No filters on content coming through to the webpages currently. This opens up the services to attacks and remote code executions.

Solution: Implement Query Filters for the databases and for input into the forms and webpoages.

3. 

Solution: