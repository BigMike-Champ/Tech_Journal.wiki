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

1. Internal traffic is not encrypted or secured.

Solution: Currently there is no encryption on traffic going between services like mysql replication or wordpress to MYSql transfer and usage. Overall this means that it can be snooped by a hostile actors. Making changes to configuration and implementing any packages or verification and key security would be useful. 

2. There is no filter on traffic that is being permitted through my firewalls across networks and internal subnetworks. 

Solution: Implement a firewall scheme utilizing zones and rules to filter traffic. This will allow me to set a default rule of dropping the traffic and filter through different zone such as Lan-to-Wan, Wan-to-OPT, WAN-to-Lan in this scheme for all current and new subnets. With these I will be able to set firewall rules and permit only needed traffic through the network.

3. The services are all using default ports to perform essential functions.

Solution: Currently everything is using a default port to perform its intended function. This while easy to setup leaves it open to attack from malicious actors who will know those ports. Changing the ports in the configurations would allow for hiding these services from attackers who arent able to directly see the machines and the services on the backend. 