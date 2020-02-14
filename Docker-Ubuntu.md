In this lab we setup a box that had Ubuntu 18.04 cloud server running on it and we had to connect this to the network and then also setup docker and the docker word press container. 
# Config
To start we had to setup the host name of the box with the command
* **Sudo hostnamectl set-hostname [name]**
and then you have to go to the config file via 
* **sudo vi /etc/cloud/cloud.cfg**
and then adding the line **preserve_hostname : true** and to check run the commands **sudo reboot** and **hostname**. 
Then to set the static IP then you would go to the file **/etc/netplan/50-cloud-init.yaml** and add the static IP data as follows for my system:
* ethernets:
* ens160:
* dhcp4: no
* addresses: [10.0.5.12/24]
* gateway4: 10.0.5.2
* nameservers:
* addresses: [10.0.5.5]
Then I went to the DNS management on MGMT01-michael and added the PTR records and the A records. Then I added a sudo user on Ubuntu via the commands
1. adduser "username"
2. Then enter the password and any other data you desire to add. 
3. usermod -aG sudo "username"
To secure SSH you go into the file /etc/ssh/sshd_config and change the line 
**PermitRootLogin yes** to **PermitRootLogin no**
then change **Allowusers** line to have your username. 
# Docker Install
1. Update packages with sudo apt update
2. Install prerequisites 
**sudo apt install apt-transport-https ca-certificates curl software-properties-common**
3. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
4. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
5. sudo apt update
6. apt-cache policy docker-ce
7. sudo apt install docker-ce
## Add user to group
1. sudo usermod -aG docker ${USER}
# Network Docker
Use the command
**sudo ufw allow 32768/tcp**
# Wordpress via Docker
First we have to make and maneuver to a new directory (for me I called it WordPress and the maneuver into that new directory. Then make a file with the command
**touch docker-compose.yml**
and then input the following data:
* version: '3.3'

* services:
*    db:
*      image: mysql:5.7
*      volumes:
*        - db_data:/var/lib/mysql
*      restart: always
*      environment:
*        MYSQL_ROOT_PASSWORD: somewordpress
*        MYSQL_DATABASE: wordpress
*        MYSQL_USER: wordpress
*        MYSQL_PASSWORD: wordpress

*    wordpress:
*      depends_on:
*        - db
*      image: wordpress:latest
*      ports:
*        - "8000:80"
*      restart: always
*      environment:
*        WORDPRESS_DB_HOST: db:3306
*        WORDPRESS_DB_USER: wordpress
*        WORDPRESS_DB_PASSWORD: wordpress
*        WORDPRESS_DB_NAME: wordpress
* volumes:
*     db_data: {}

Run the command to build it via the command **docker-compose up -d** 
Then You just have to build you WordPress Page.