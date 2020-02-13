In this lab we setup a box that had Ubuntu 18.04 cloud server running on it and we had to connect this to the network and then also setup docker and the docker word press container. 
# Config
To start we had to setup the host name of the box with the command
* **Sudo hostnamectl set-hostname [name]**
and then you have to go to the config file via 
* **sudo vi /etc/cloud/cloud.cfg**
and then adding the line **preserve_hostname : true** and to check run the commands **sudo reboot** and **hostname**. 
Then to set the static IP then you would go to the file **/etc/netplan/50-cloud-init.yaml** and add the static IP data as follows for my system:
* (Insert here)
Then I went to the DNS management on MGMT01-michael and added the PTR records and the A records. Then I added a sudo user on Ubuntu via the commands
1. adduser "username"
2. Then enter the password and any other data you desire to add. 
3. usermod -aG sudo "username"
To secure SSH you go into the file /etc/ssh/sshd_config and change the line 
**PermitRootLogin yes** to **PermitRootLogin no**
then change **Allowusers** line to have your username. 
# Docker Install

