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
(image)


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
(inage)

The following command allows us to interact with the Message Queue service
```
sudo microstack.rabbitmqctl list_queues
```
![image](https://user-images.githubusercontent.com/54716786/157277157-0596330f-0035-4c59-9fbd-cb0ac75688f7.png)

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




### Tutorial 7:





### Tutorial 8:





### Tutorial 9:





### Tutorial 12:



