## To create a pool in Packet tracer DHCP
* On the server go to the services tab
* I then enabled the DHCP service
* I then for each pool Id copy the serverPool(Cant be changed) and change the information to be whatever it is supposed to be
* Used Subnet Table for it to be correct
* Went to the core switch next and assigned a ip helper address.
* Went into the vlan configure CLI(config interface vlan XXX)
* Command: ip-helper-address [DHCP address]
* Repeat for each VLAN