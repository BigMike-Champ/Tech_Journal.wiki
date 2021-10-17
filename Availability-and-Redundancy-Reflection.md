## Availability and Redundancy Security Reflection:
Here are 3 problems in the architecture:

1. Internal traffic is not encrypted or secured.

Solution: Currently there is no encryption on traffic going between services like mysql replication or wordpress to MYSql transfer and usage. Overall this means that it can be snooped by a hostile actors. Making changes to configuration and implementing any packages or verification and key security would be useful. 

2. There is no filter on traffic that is being permitted through my firewalls across networks and internal subnetworks. 

Solution: Implement a firewall scheme utilizing zones and rules to filter traffic. This will allow me to set a default rule of dropping the traffic and filter through different zone such as Lan-to-Wan, Wan-to-OPT, WAN-to-Lan in this scheme for all current and new subnets. With these I will be able to set firewall rules and permit only needed traffic through the network.

3. The services are all using default ports to perform essential functions.

Solution: Currently everything is using a default port to perform its intended function. This while easy to setup leaves it open to attack from malicious actors who will know those ports. Changing the ports in the configurations would allow for hiding these services from attackers who aren't able to directly see the machines and the services on the backend. 

4. The data that is in transit for the Mysql replication is not encrypted. This means that any data posted to the web application can be seen by anyone snooping in the traffic and obtain credentials, plugin information and whatever is sent between mysql instances.

Solution:
The solution would be to implement encryption between the MySQL instances both in transit and rest and then implement in a way that does not reduce the replication speed. This would be done in the configuration perhaps so it can be managed on both ends of the connection.