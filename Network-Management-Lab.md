In this lab, I went into my environment on Vspheer in order to set up a system to manage the finer points of the LAN that I am working in. To do this we used a service known as [[SNMP]]. This stands for Simple Network Management Protocol and it is running on AD01, MGMT01, Web01 and NM01. Ad01 is still the windows core, MGMT01 is windows as well with the GUI, Web01 is running CentOS and so is NM01. The firewall is still running pfsense.
# Setup
First I went and networked web01 with an IP of 10.0.5.200 and gave it a hostname using nmtui command interface and tool.
Using the commands adduser, passwd, and sudo -aG wheel and add a named sudo user called "mciahel"
I had to make sure I had accurate DNS Entries on ad01, web01, and fw01
# Enable
To enable the SNMP service over the pfsense firewall, I went into my WKS01 box and then went to the web manager and then input the data. 
* I enabled it
* Set the location to Lakeside
* The contact as my name
* The [[community string]] as SYS265
* I also bound to the LAN interface.
* I then restarted the SNMP service with the command systemctl restart snmpd.service
# NMON01
I then went to my CENTOS 7 Box called nmon 01 cabled it to the LAN, and did the config using nmtui again with the IP this time being 10.0.5.11. I then also created the DNS records for this box and used the same commands as before I then went into the config file at "/etc/ssh/sshd_config" and changed the PermitRootLogin.
I then went and used the command sudo yum install net-snmnp-utils.
# Configs
I then went to the config file which was under /etc/snmp/snmpd.conf
I then made a copy and changed the file to have the lines
* com2sec mynetwork 10.0.5.0/24 SYS265
* group myROGroup v2c myNetwork
* view all included .1 80
* access myROGroup "" noauth exact all none none
I then used systemctl to enable and start the snmpd service and check the status
I then added the port 161/udp through
* sudo firewall-cmd --zone=public --permanent --add-port=161/udp.
# AD01 SNMP Service
To enable the services on AD01 I went to the MGMT and enabled on the server features at top left.
And then enable SNMP tools on the MGMT servers by using the enable features and selecting it through MGMT
To enable the [[remote management]] I used the command
## New-PSSession -ComputerName ad01-michael
I then used the command
## Set-NetFireallRule -DisplayGroup *Remote Event Log Management* -Enabled True
I then setup the security service rule through the console and then set it to only accept the tags nmon01-michael I then restarted the SNMP service. To get data I went wwith the command
## snmpwalk -Os -c SYS265 -v2c ad01-michael | wc -1
## snmpwalk -Os -c SYS265 -v2c ad01-michael
