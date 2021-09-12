This is the steps taken to Network Vyos2 Firewall and setup connectivity and redundancy:

## Networking Scheme
* Eth0 = 10.0.17.84/24 on the WAN
* Eth1 = 10.0.5.3/24 on the LAN 

## Networking Configuration
Use the following Commands to set Addresses and Describe the interface:

```
set interfaces ethernet eth0 address '10.0.17.84/24'
set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'LAN'
```


To set the hostname and the name-server for the Vyos box utilize the following:

```
set system host-name 'vyos2-mike'
set system name-server '10.0.17.2'
```

To utilize Nat rules for connectivity

```
set nat source rule 10 description 'Lan to wan connectivity'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
```

To set routing on the box:
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```

To set DNS forwarding to go both from WAN to LAN and LAN to WAN

```
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding allow-from '10.0.17.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding listen-address '10.0.17.114'
```



## Redundancy Configuration
Two separate VRRP groups have to be made, one for the LAN and one for the WAN:
For the LAN
```
set high-availability vrrp group SEC-440-LAN interface 'eth1'
set high-availability vrrp group SEC440-LAN preempt-delay '10'
set high-availability vrrp group SEC440-LAN priority '100'
set high-availability vrrp group SEC440-LAN virtual-address '10.0.5.1/24'
set high-availability vrrp group SEC440-LAN vrid '20'
```
For the WAN
```
set high-availability vrrp group wangroup13 interface 'eth0'
set high-availability vrrp group wangroup13 preempt-delay '10'
set high-availability vrrp group wangroup13 priority '100'
set high-availability vrrp group wangroup13 virtual-address '10.0.17.114/24'
set high-availability vrrp group wangroup13 vrid '164'
```


## Port Forwarding
NAT rule for SSH
```
set nat destination rule 20 description 'SSH from WAN to LAN'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.5.100'
```
To set a HTTP rule for Vyos1

```
set nat destination rule 10 description 'Port Forwarding HTTP from WAN to Web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
```

Set an SSH listener:
`set service ssh listen-address '10.0.5.114'`

Config File Here: [Vyos2](https://github.com/BigMike-Champ/Tech_Journal/blob/master/Configs/vyos2.config.txt)