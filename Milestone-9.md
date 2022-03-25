# PreRequisites:

## Microstack reinstallation

## Ip forwarding
Update the value:
```sysctl -w net.ipv4.ip_forward=1```

Update the settings:
Edit the file:

``` vi /etc/sysctl.conf```

Uncomment the following line:

```net.ipv4.ip_forward = 1```

# Tasks:

## Create a new domain called "yourname" with a a description of "yourname's domain"


```openstack --insecure domain create --description "Mike's Domain"  Mike```

![image](https://user-images.githubusercontent.com/54716786/159516277-662bdef9-12e0-427e-b95a-3514c5a0946a.png)
![image](https://user-images.githubusercontent.com/54716786/159516959-906e038a-11c7-4a42-9bf3-7093d881a51f.png)


## Create a new user with administrative powers over your new domain called yourname-adm



## Enable multi tenancy (See the Tenancy Documentations) so that you can log into a named domain.  (The default one is called "Default)


## Create  a Project within the new domain called SYS350



## Give your new administrator 'member' and 'admin' roles over your new project within your new domain.



## Create a new keypair called sys350



## Create a new network called sys350 with the following subnet 172.16.99.0/24



## Create a router that connects sys350 with the external network (10.20.20.0/24)



## Create a new Security Group for sys350 that allows inbound SSH, ICMP and RDP.

## Make an Instance:
Cirros:



Bullseye
![image](https://user-images.githubusercontent.com/54716786/160213675-4bc97d0c-125e-47f7-8054-2b459210b4b8.png)
