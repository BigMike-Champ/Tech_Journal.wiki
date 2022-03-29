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

Download and run the ```admin-rc.sh``` with the command ```source ~/Downloads/admin-openrc.sh``` and putting in your admin creds.

## Create a new user with administrative powers over your new domain called yourname-adm

Utilize the following commands:

```
openstack --insecure user create --domain Mike --password <password> <admin user>
openstack --insecure role add --domain Mike --user-domain Mike --user <admin user> admin
```


## Enable multi tenancy (See the Tenancy Documentations) so that you can log into a named domain.  (The default one is called "Default)


Run the following code in the newly created domain

```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF

sudo snap restart microstack.horizon-uwsgi
```
## Create  a Project within the new domain called SYS350

The way we create a projct is with the following command
```openstack --insecure project create --domain Mike SYS350```

## Give your new administrator 'member' and 'admin' roles over your new project within your new domain.
```
openstack --insecure role add --project SYS350 --project-domain Mike --user michael-adm --user-domain Mike member
openstack --insecure role add --project SYS350 --project-domain Mike --user michael-adm --user-domain Mike admin
```
## Create a new keypair called sys350

Next we have to log in as the domain admin account and download the openrc.sh file.

```source ~/Downloads/SYS350-openrc.sh```

We assign the keypair with the project with the following 

```openstack --insecure keypair create --private-key ~/Downloads/sys350.pem --type ssh sys350```

## Create a new network called sys350 with the following subnet 172.16.99.0/24

Utilize the following commands:

To create the network: 

```openstack --insecure network create sys350```

To create a subnet:
```
openstack --insecure subnet create --network sys350 --subnet-range 172.16.99.0/24 --allocation-pool start=172.16.99.101,end=172.16.99.200 --dns-nameserver 8.8.8.8 sys350subnet
```

## Create a router that connects sys350 with the external network (10.20.20.0/24)

To create the router and allow for outbound traffic:
```
openstack --insecure router create sys350router
openstack --insecure router set --external-gateway external sys350router
openstack --insecure router add subnet sys350router sys350subnet
openstack --insecure floating ip create external
```

## Create a new Security Group for sys350 that allows inbound SSH, ICMP and RDP.

Utilize the following commands to create the security groups:

```
openstack --insecure security group create sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 3389:3389 --protocol tcp --ingress sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --protocol icmp --ingress sys350securitygroup
```

## Make an Instance:
## Cirros:

Use the command:

```
openstack --insecure server create --flavor m1.small --image cirros --network sys350 --key-name sys350 sys350-cirros
```

Assign a floating IP:

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip sys350-cirros $IP
```

Attach the security group:

```
openstack --insecure server add security group sys350-cirros sys350securitygroup
```

SSh in:
```
ssh cirros@10.20.20.50 -i ~/Downloads/sys350.pem
```
![image](https://user-images.githubusercontent.com/54716786/160253394-5400f562-5bc3-4132-bcf3-8d5b88acb183.png)


## Bullseye:

Using the bullseye image we setup a bullseye image:

```
openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/debian-11-generic-amd64.qcow2 --public bullseye
```

And assigned the security group and floating ip and create flavor:

```
openstack --insecure server create --flavor m1.small --image bullseye --network sys350 --key-name sys350 bullseye
openstack --insecure server add floating ip bullseye $IP
openstack --insecure server add security group bullseye sys350securitygroup
```

Since we used the same floating ip if we delete the known hosts file we will be able to go in and ssh in:

```
ssh debian@10.20.20.170 -i ~/Downloads/sys350.pem
```
![image](https://user-images.githubusercontent.com/54716786/160213675-4bc97d0c-125e-47f7-8054-2b459210b4b8.png)


## Reflection:

Openstack while free can at times not be free. The nature of it being free means that it does not have nearly the same resources dedicated to it which means that features and ease of use capabilities don't necessarily get the development time needed. The benefit that a product such as vcenter has is that it has a self sustaining team that can focus on issues around vcenter whereas an opensource software is reliant on when the develops can get around to it. Also die to the free nature it is not as likely to be compatible with all types of hardware or at least as many as vcenter. 
