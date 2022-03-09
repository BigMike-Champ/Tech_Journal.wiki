## Openstack Tutorials


### Fix GUI

If you get a GUI error then use the following commands in order to fix the error.

```
sudo systemctl restart snap.microstack.horizon-uwsgi 
sudo systemctl restart snap.microstack.*
```
### Tutorial 2:

First command run to list all launched instances was the following
```
microstack.openstack server list --all-projects
```
![image](https://user-images.githubusercontent.com/54716786/157537357-c4467049-af33-478d-ad21-4ffbdf34f4aa.png)


Next we interacted with the MYsql database:

To get the password:
```
sudo snap get microstack config.credentials.mysql-root-password
```
To connect and show databases:
```
sudo microstack.mysql -u root -p
mysql> show databases;
```
![image](https://user-images.githubusercontent.com/54716786/157537531-bbbaf517-28ab-46c1-9993-80cdad67ee1f.png)

![image](https://user-images.githubusercontent.com/54716786/157537396-d1d4fdee-2e56-448b-b9c4-edbec06db891.png)

The following command allows us to interact with the Message Queue service
```
sudo microstack.rabbitmqctl list_queues
```
!![image](https://user-images.githubusercontent.com/54716786/157537461-753a9009-8c1c-4b72-8502-61276fa819d9.png)
To Log into the Dashboard follow [[Milestone 7]]
![image](https://user-images.githubusercontent.com/54716786/157277548-4a73099c-d289-4f43-9a1a-7c18a1d28367.png)

Setup Openstack Clients:
```
https://ubuntu.com/tutorials/explore-openstack-components-and-set-up-an-openstack-client?_ga=2.146881460.2033547682.1635886048-101124649.1620717846#7-set-up-the-openstack-client
```
![image](https://user-images.githubusercontent.com/54716786/157277986-c3c5a24a-8d9a-43e6-8d73-625bbab89d1c.png)


### Tutorial 3:

To list the Services
```
openstack --insecure catalog list
```
![image](https://user-images.githubusercontent.com/54716786/157278770-8d4fd28b-6737-429d-8b7e-9e6d34f0103f.png)


To list all the users:
```
openstack --isnecure user list
```
![image](https://user-images.githubusercontent.com/54716786/157279179-e3c47206-ac83-4764-ae8a-0ebf11df34d6.png)


To list all images with the glance service
```
openstack --insecure image list
```
![image](https://user-images.githubusercontent.com/54716786/157279402-7d00c277-1e12-4aa6-90ed-20de16ddbf30.png)

To show all networks and subnets/other network based information:
```
openstack --insecure network list
```
![image](https://user-images.githubusercontent.com/54716786/157279665-ee259b5f-75b9-4c6b-ae83-d4ee845694df.png)


To show all instances and hyperv hosts use the follwoing command
```
openstack --insecure hypervisor list
```
![image](https://user-images.githubusercontent.com/54716786/157279848-02a33f4a-360f-4185-a0c2-b22a1cd2b299.png)

To show storage services
```
Openstack --insecure volume list
```
![image](https://user-images.githubusercontent.com/54716786/157280332-f33f96d6-d64d-40b7-8b4f-5c4a56b155f3.png)


### Tutorial 4:

Changing the Password for our admin user:

(second part of Lab 7)
[[Milestone 7]]

Running the command to change the password for CLI use:
```
source ~/Downloads/admin-openrc.sh
```
![image](https://user-images.githubusercontent.com/54716786/157282432-59bb30ed-755d-4dc0-a4f6-16453e6bb9cf.png)


### Tutorial 5:

Deploying and Ubuntu 20 Image
```
openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04
```
![image](https://user-images.githubusercontent.com/54716786/157287652-e6f2b140-98f0-4707-8550-54aa418f9a19.png)

Deploying Ubuntu 18 Image:
```
openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/bionic-server-cloudimg-amd64.img --private 18.04
```
![image](https://user-images.githubusercontent.com/54716786/157288625-df1dccc1-d015-4f54-a79b-8378198ee4c2.png)


```
openstack --insecure image list
```
![image](https://user-images.githubusercontent.com/54716786/157288953-ef2d6915-ecae-4c26-8eb4-48020483c43e.png)


To manage images through the dashboard:

Admin - Compute Images and then Create the image
![image](https://user-images.githubusercontent.com/54716786/157312986-52bc7632-b42e-4763-88a7-982562a0be2a.png)
![image](https://user-images.githubusercontent.com/54716786/157313183-fe66957c-5e7c-4090-9e9c-fd9e73082aad.png)

You can see the images in the Database
![image](https://user-images.githubusercontent.com/54716786/157313488-fc202175-8a3c-4ccb-8cfe-d8bb4b56af68.png)

To make a flavor in command line
```
openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor
```
![image](https://user-images.githubusercontent.com/54716786/157314095-8bdad2f7-8a33-4903-afb4-72e7e533d1df.png)

To list flavors
```
 openstack --insecure flavor list
```
![image](https://user-images.githubusercontent.com/54716786/157314194-524e3201-a336-4784-8564-7c4db5a6ee99.png)

To manage Flavors in the dashboard:
Admin -> Compute -> Flavors 
![image](https://user-images.githubusercontent.com/54716786/157314289-243ad4d5-f8f7-4db5-be90-a63cb7059e06.png)

![image](https://user-images.githubusercontent.com/54716786/157314456-3af79a99-1f75-4fc4-bae5-07de3a62d959.png)


### Tutorial 6:

To create a Domain in the CLI:
![image](https://user-images.githubusercontent.com/54716786/157339532-7aecf7be-0322-4288-a969-97d53b35aeb1.png)

To list domains through the CLI:
![image](https://user-images.githubusercontent.com/54716786/157339868-6f198c17-5164-4160-9227-1c27d1276a8e.png)

To create a User to manage Identities
```
openstack --insecure user create --domain mydomain --password admin admin
openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin

```
![image](https://user-images.githubusercontent.com/54716786/157343902-7f6b91e7-9e79-41cb-9a96-1fd0c1e3cef1.png)
 To enable Multidomain support
```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF

sudo snap restart microstack.horizon-uwsgi
```
![image](https://user-images.githubusercontent.com/54716786/157344535-5e42fbcd-61ff-401a-a489-56919f2af677.png)


Manage roles:
```
openstack --insecure role create _member_
```
![image](https://user-images.githubusercontent.com/54716786/157344734-5acfc6b5-848b-4329-bdce-8b10ae34e2c2.png)

```
openstack --insecure role list
```
![image](https://user-images.githubusercontent.com/54716786/157344757-b0f1745e-5ddf-4b0f-99cc-6a5334d50b11.png)


Manage Projects:

Creation:
```
openstack --insecure project create --domain mydomain myproject
```
![image](https://user-images.githubusercontent.com/54716786/157345395-b9a37747-2785-4020-a385-bc010d21a38a.png)

List them all:
'''
openstack --insecure project list --domain mydomain
'''
![image](https://user-images.githubusercontent.com/54716786/157345441-43e6f180-2747-40ab-b47c-09d901402325.png)

In gui:
Go to Identity -> Projects and click the Create Project


Manage Users and Groups:

To create a User

```
openstack --insecure user create --domain mydomain --password mypassword myuser
```
![image](https://user-images.githubusercontent.com/54716786/157345767-189d7ccf-cb8f-48dd-9e0c-c087700666cb.png)

```
openstack --insecure user list --domain mydomain
```
![image](https://user-images.githubusercontent.com/54716786/157345841-038945b7-2b29-4d8d-97f9-17acc8a9a662.png)


Create a group:

```
openstack --insecure group create --domain mydomain mygroup
```
![image](https://user-images.githubusercontent.com/54716786/157346133-9fd99b2d-c727-42ca-827d-afaece190419.png)


List the groups:

```
openstack --insecure group list --domain mydomain
```
![image](https://user-images.githubusercontent.com/54716786/157346260-fef954dc-57c7-4d75-813d-30eaaafb6710.png)


For GUI:
Identity -> Users and click the Create User/Create Group

Manage Membership:

Add a user to a group:
```
openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser
```

Add a member role to the group:
```
openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member
```
![image](https://user-images.githubusercontent.com/54716786/157347253-94f7546b-7d7d-4e06-8b51-f84056b36b61.png)



IN GUI:
Identity -> Groups -> Actions -> Groupname -> Manage members -> Add users/Groups -> 



Admin Setup:

```
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member

openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin
```
![image](https://user-images.githubusercontent.com/54716786/157348681-21acd51e-11fe-41b8-8463-739b5676e3fb.png)

(Provess of Admin)


Run as Admin/mydomain not full admin:
![image](https://user-images.githubusercontent.com/54716786/157348994-9f737948-585a-4b02-9f74-12ed26dbd6fe.png)

### Tutorial 7:

Switching to another user account:

Switch after downloading RC file
```
source ~/Downloads/myproject-openrc.sh
```

Get Global images:
![image](https://user-images.githubusercontent.com/54716786/157351338-f1466a89-9d13-4f86-bd73-cd54c8b4eab9.png)

Cant see private images


Making a keypair
```
openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair
```

![image](https://user-images.githubusercontent.com/54716786/157351532-1ecd1984-8cb6-4ace-9b52-3b1b791eae62.png)

Listing Keypairs:
![image](https://user-images.githubusercontent.com/54716786/157351604-35966522-9779-4bb0-95de-432f30114a3e.png)

GUI:
Project -> Compute -> Key Pairs -> make Key Pair



### Tutorial 8:

Look at topology got o:
Project -> Network -> Network Topology

![image](https://user-images.githubusercontent.com/54716786/157351803-ff2b9608-31db-42ba-8126-91b337553422.png)

Create a Network:
```
openstack --insecure network create mynetwork
```
![image](https://user-images.githubusercontent.com/54716786/157352014-76abc7c9-1591-42ad-8e14-1eb929c1ef3d.png)

List them:

![image](https://user-images.githubusercontent.com/54716786/157352043-3c564b84-e16f-4148-bfb6-80f881878dd6.png)

Create a subnet:
```
openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet
```
![image](https://user-images.githubusercontent.com/54716786/157352210-6f1078c2-d961-48c7-bdcf-de6e08dbb21a.png)

List subnets:
```
openstack --insecure subnet list
```
![image](https://user-images.githubusercontent.com/54716786/157352254-bdaa972e-92ac-47b9-95cd-c17337eda389.png)

Create router:
```
openstack --insecure router create myrouter
```
![image](https://user-images.githubusercontent.com/54716786/157352487-05a8a0c4-8115-4d8d-9e09-bab2b5a35b6c.png)
 
List routers

![image](https://user-images.githubusercontent.com/54716786/157353193-5e60edfa-21cb-4e34-bc41-3aaa7d9e954c.png)

Set External Network Gateway:
```
openstack --insecure router set --external-gateway external myrouter
```

Attach router to subnet:
```
openstack --insecure router add subnet myrouter mysubnet
```
![image](https://user-images.githubusercontent.com/54716786/157353957-618207a2-bfed-4420-b75c-2a78eb73326e.png)

Gui:
Project -> Network -> Routers -> Create Router
Interfaces -> Add Interface -> Attach


Manage Floating IP's

Allocation:
```
openstack --insecure floating ip create external
```
![image](https://user-images.githubusercontent.com/54716786/157353887-94cee140-90ea-4759-b596-97551d4c0e0e.png)

List:
```
openstack --insecure floating ip list
```
![image](https://user-images.githubusercontent.com/54716786/157353935-f29436af-a123-4e19-bc2f-8b7460f79b34.png)


IN GUI:

Project -> Network -> Floating IPs and click the Allocate IP to Project button on the right

Security Groups:

Create:
```
openstack --insecure security group create mysecuritygroup
```
![image](https://user-images.githubusercontent.com/54716786/157354199-d9cad8b3-c46c-40f5-809b-871ccaf26b84.png)

List:
```
openstack --insecure security group list
```
![image](https://user-images.githubusercontent.com/54716786/157354258-cc915b9a-be62-47aa-8e7e-634ebe86f3c8.png)

Add rule:
```
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup
```
![image](https://user-images.githubusercontent.com/54716786/157354302-36e96fd0-26cc-4a2e-a79f-e2ad3b902971.png)

List rule:
```
openstack --insecure security group rule list mysecuritygroup
```
![image](https://user-images.githubusercontent.com/54716786/157354429-c8c89665-2238-49f7-b384-8c021d3216af.png)


IN GUI:

Project -> Network -> Security Groups and click the Create Security Group button on the right:



### Tutorial 9:

To log in with different credentials on CLI
```
source ~/Downloads/myproject-openrc.sh

```

![image](https://user-images.githubusercontent.com/54716786/157496791-1a528d69-4faf-44ea-a8c2-dc943f1b39cc.png)

To launch an instance
```
openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance
```
![image](https://user-images.githubusercontent.com/54716786/157497401-b544b5de-3bb1-41e6-9e83-8a4dca60624c.png)

To list instances

![image](https://user-images.githubusercontent.com/54716786/157497733-94e0d96d-7a6b-454d-8488-235d2915fd42.png)


Floating IP:

To associate a floating IP
```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip myinstance-1 $IP
```
![image](https://user-images.githubusercontent.com/54716786/157502754-9e58b3ae-2add-4861-bf2c-1dcb4cd88cb9.png)

Attaching a security group:

Set the permissions for the keypair:
```
chmod 0400 /home/guardian/Downloads/mykeypair.pem
```

To attempt to ssh
```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```

To attach the security group
```
openstack --insecure server add security group myinstance-1 mysecuritygroup
```


Accessing an instance:

```
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```
![image](https://user-images.githubusercontent.com/54716786/157504073-10ac22c4-22e9-42a0-828f-02b119b5845d.png)
Ctrl + D to close connection

Delete instance:
```
openstack --insecure server delete myinstance-2
```
![image](https://user-images.githubusercontent.com/54716786/157504850-5db391e7-0fa5-4f2b-bf20-7e720dde9f86.png)


### Tutorial 12:
Tear down our microstack environment

Stopping Microstack
```
sudo snap stop microstack

```

Starting microstack:
```
sudo snap start microstack
```

Enabling:
```
sudo snap enable microstack
```
Disabling:
```
sudo snap disable microstack
```

Purge:
```
sudo snap remove --purge microstack
```


Uninstall:
```
sudo snap stop microstack
sudo snap remove --purge microstack
sudo snap remove --purge openstackclients
rm -rf ~/snap/microstack/
rm -rf ~/snap/openstackclients/
sudo reboot
```