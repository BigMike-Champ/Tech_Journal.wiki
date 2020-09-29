To configure the router we set interfaces with the commands
* enable 
* configure
* interface [interface desired]
* ip address [interface ip] [255.0.0.0]
* no shutdown
* exit
* interface [serial desired]
* ip address [interface ip] [255.0.0.0]
* no shutdown

Do this for all routers

To make the Static NAT
* R1(config)#interface fastEthernet 0/0(choose interface)
* R1(config-if)#ip nat inside(Set internal network address)
* R1(config-if)#exit
* R1(config)#interface serial 0/0/0(set as port for outbound)
* R1(config-if)#ip nat outside(go to server through his connection)
* R1(config-if)#exit

to configure the actual route

* (config)#ip route [hop 1 net address] [255.0.0.1] [destination address]
* (config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
This is done for all connection from source to destination  