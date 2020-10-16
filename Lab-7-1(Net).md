 ****To configure OSPF (Dynamic) routing the steps are as follows:****

1. Configure ports Ip addresses on routers
2. Create ospf instance: (router ospf #>0)
3. Tell it to advertise on a network/area(we did 0 or all local connections here)

network [network address of port/connection] [wildcard mask(255-last octet)] area [0]

