## Installation

I utilized the following commands to install the Openstack service:

```
sudo snap install microstack --devmode --beta
sudo microstack init --auto --control
microstack launch cirros -n test
```
Then the following command was used to generate a password for the admin account to log in
```
sudo snap get microstack config.credentials.keystone-password
```
Then after navigating to the ip of https://10.20.20.1 we are able to login and then change the admin password by going to the admin button in the top left and then settings, Change Password. 
Change the password then run

```source ~/Downloads/openrc.sh```

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/7.png)

## Reflection

This lab was interesting however it was difficult as I had issues with the installation due to the nature of the super box and the way I needed to get the image. 