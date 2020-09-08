Network Table

| VLAN | VLAN NAME | Hosts Needed | Network | Netmask | Router Address |
|---|---|---|---|---|---|
| 1 | Management|250|10.4.10.0|/24|10.4.10.1| 
| 100 | FACSTAFF|200|10.4.11.0|/24|10.4.11.1| 
| 110 | Student|450|10.4.8.0|/23|10.4.8.1| 
| 130 | Stulab1|35|10.4.12.0|/26|10.4.12.1| 
| 140 | STULAB2|35|10.4.12.64|/26|10.4.12.65| 
| 200 | StuWireless|900|10.4.0.0|/22|10.4.0.1| 
| 210 | FS Wireless|650|10.4.4.0|/22|10.4.4.1| 


# Commands Used:
* enable - start editing goes from > to #
* config - Go into config mode(appears next to colon)
* interface range FastEthernet 0/x-y - config ports (switches to config-if-range)(If VLAN Doesnt exist it adds auto)
* switchport access vlan x -adds vlan to port
* ip routing (makes routing a thing on core switch)
* interface vlan XXX
* ip address _router IP for VLAN_  _Subnet_

Used the GUI to set Trunk ports. Had to check the box with the numbers to ensure all VLANS included in access to Trunk. 
