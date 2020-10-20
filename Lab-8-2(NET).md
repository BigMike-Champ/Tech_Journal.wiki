Here we used BGP

This is how we connect to ISPs

The way to set it up is on all ISP routers and border routers you must set up the BGP:

## Steps

On border router set a default rout with

ip route 0.0.0.0 0.0.0.0 [internet isp address]

default-information originiate (TO allow for ospf config broadcast to ISP routers

redistribute ospf 1 (to send to routers)

## Then for the actual BGP you have to do the following:

router bgp [AS NUMBER OF NETWORK}

neighbor [ip of next router port] remote-as [next router in WAN AS NUMBER]

network [net address] mask [mask] (TYpe this for every single connected network to each router)


