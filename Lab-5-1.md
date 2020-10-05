# Static NAT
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

To configure a route:
* R1(config)#ip route [source] 255.0.0.0 [destination]
* R0(config)#ip route [NAT Address] 255.0.0.0 [destination]

 In this lab we did this to both routers

# Setting up NAT
* R1(config)#interface [internal interface]
* R1(config-if)#ip nat inside
* R1(config-if)#exit
* R1(config)#interface [outwards facing interface]
* R1(config-if)#ip nat outside
* R1(config-if)#exit
 
## Static rule:
On border router
*  ip nat inside source static [private ip] [mapped ip]
