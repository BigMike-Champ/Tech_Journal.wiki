In this lab we setup a box that had Ubuntu 18.04 cloud server running on it and we had to connect this to the network and then also setup docker and the docker word press container. 
# Config
To start we had to setup the host name of the box with the command
* **Sudo hostnamectl set-hostname [name]**
and then you have to go to the config file via 
* **sudo vi /etc/cloud/cloud.cfg**
and then adding the line **preserve_hostname : true** and to check run the commands sudo reboot and hostname. 
