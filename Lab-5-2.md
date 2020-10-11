# PAT

## Setup:
* Set up port addresses
* The routes
* and the inside and outside interface
* [[Lab 5-1]]

## CReate the address pool
* ip nat pool [name] [public ip] [public ip end range] netmask [255.0.0.0]

## Access list
* access-list [#] permit [internal ip network] 0.0.0.255

##Assign to an interface
* R1(config)#ip nat inside source list [#] pool [name] overload


##Simulation mode and filters

Push the simulation mode button to see the packet go through the network and you can filter for different specific packet types.