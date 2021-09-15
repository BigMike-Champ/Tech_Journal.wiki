## Networking:
Located on the OPT network utilizing 10.0.6.0/24 network scheme

## HAProxy
To utilize HAproxy for our purposes first we had to install the package.
```
sudo apt install haproxy
```
Then edit the configuration file and add the following lines located at **/etc/haproxy/haproxy.cfg**
at the bottom of the file add the following lines:

```
frontend web-frontend
   bind *:80
   mode http
   default_backend

backend web-backend
   balance roundrobin
   server web-server1 10.0.5.100:80 check
   server web-server2 10.0.5.101:80 check
```

Here the receiving is bound to any ip, physical or virtual on port 80 and the balance is forwarded to our two web servers which are checked round robin style.

Then the config file has to be checked using the command 

```haproxy -c -f /etc/haproxy/haproxy.cfg```

once it says its valid then you can set the service to start using

```
sudo systemctl enable haproxy.service
sudo systemctl start haproxy.service
```

## Keepalivd
First install keepalivd to use to setup a virtual IP by using the command
```sudo apt-get install keepalived```

then you have to create the config file at **/etc/keepalived/keepalived.conf**
In this file include the following

```
vrrp_instance VI_1 { 
    interface ens160 
    state BACKUP 
    virtual_router_id 51 
    priority 100 
    advert_int 2 
    unicast_src_ip 10.0.6.11 #IP of this device 
    unicast_peer{ 
        10.0.6.10 #IP of peer device 
    } 
    virtual_ipaddress { 
        10.0.6.12 dev ens160 label ens160:vip 
    }
}
```


## Netplan:
To network ubuntu you have to use netplan and this is done by editing the file
```sudo vim /etc/netplan/00-install-config.yaml```
then add to the file the following:

```
network:
    ethernets:
       ens160:
          Dhcp4: false
          Addresses: [10.0.6.11/24]
          Gateway: 10.0.6.3
          Nameservers:
             Addresses: [10.0.6.3]
Version: 2
```
 Replace the values with your desired values and then reboot and the system should be applied

## Config:
To chnage the hostname put the desire hostname in /etc/hostname
then reboot

## Config Files

* Keepalivd: [here](https://github.com/BigMike-Champ/Tech_Journal/blob/master/export2/keepalived.conf.ha2)
* HAProxy: [here](https://github.com/BigMike-Champ/Tech_Journal/blob/master/export2/haproxy.cfg.ha2)
* 00-install-config.yaml: [here](https://github.com/BigMike-Champ/Tech_Journal/blob/master/export2/00-installer-config.yaml.ha2)

