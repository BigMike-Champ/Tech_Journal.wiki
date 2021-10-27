# VM Cleanup:

## The following are the changes Made to each system to remove redundancy from the network:

### HA1:

* Shutdown VRRP and HAProxy
* Shutdown Box

Reason: 
The webservers will be shutdown so the purpose of the redundancy redirects is no longer needed.

### HA2:
* Shutdown VRRP and HAProxy
* Shutdown Box

Reason: 
The webservers will be shutdown so the purpose of the redundancy redirects is no longer needed.

### VYOS1:
* Changed the DNS forwarding to come from the new IP of Rocky
* Removed the forwarding rule to VRRP on HA and switched it to IP on rocky
* Removed Virtual IP on LAN
* Removed Virtual IP on WAN
* Removed Virtual IP on OPT

Reason:

Redundancy is no longer needed and these boxes are decommissioned. The commands used to do this were the same as used in the setup of these services just changing values. Except the VRRP which involved running the command

```delete service vrrp```

and then the values that they held.


### VYOS2:
* Changed the DNS forwarding to come from the new IP of Rocky
* Removed the forwarding rule to VRRP on HA and switched it to IP on rocky
* Removed Virtual IP on LAN
* Removed Virtual IP on WAN
* Removed Virtual IP on OPT

Reason:

Redundancy is no longer needed and these boxes are decommissioned. The commands used to do this were the same as used in the setup of these services just changing values. Except the VRRP which involved running the command

```delete service vrrp```

and then the values that they held.

### U1, U2, U3:
* Shutdown the Replication
* Shutdown the boxes
* Uninstalled the VRRP service

Reason:
These boxes are no longer needed as the web application has been decommissioned.


### Web01:
* Remove VRRP
* Shutdown Box

Reason:
These boxes are being decommissioned therefore they need to be shutdown

### Web02:
* Remove VRRP
* Shutdown Box

Reason:
These boxes are being decommissioned therefore they need to be shutdown.

## Reflection:
Overall this process showed me how many different moving parts are needed to build just a simple redundant network and to be able to maintain these connections against failure. The amount of virtual IP's was difficult to keep track of and ensuring that packets went to the correct places was a major hurdle. I cant even imagine how convoluted and complex a SECURE redundant framework would be to manage.
