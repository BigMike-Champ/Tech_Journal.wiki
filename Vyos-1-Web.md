
# Vyos Web Configurations

## New Networking Interfaces:
The commands as follows were utilized to set up the OPT interface and allow for a virtual address in order for the redundancy to apply to OPT network assets.
```
set interfaces ethernet eth2 address '10.0.6.1/24'
set interfaces ethernet eth2 description 'OPT'
```
To set up  the vrrp on the new interface.
```
set high-availability vrrp group SEC440-OPT interface 'eth2'
set high-availability vrrp group SEC440-OPT preempt-delay '10'
set high-availability vrrp group SEC440-OPT priority '100'
set high-availability vrrp group SEC440-OPT virtual-address '10.0.6.3/24'
set high-availability vrrp group SEC440-OPT vrid '70'
```

I also had to allow DNS to work through the new interface so I added an allow from and a listen address.
```
set service dns allow-from 10.0.6.0/24
set service dns listen-address 10.0.6.1
set service dns listen-address 10.0.6.3
```

## NAT rules:
I had to change the Nat forwarding rule to point to the HAproxy virtual Ip instead of web01.

```
set nat destination rule 20 translation address 10.0.6.12
```

## Configuration:
* [Here](https://github.com/BigMike-Champ/Tech_Journal/blob/master/Lab2-Vyos/vyos1.config.txt.2)