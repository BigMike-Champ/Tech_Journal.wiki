In this lab, I went into my environment on Vspheer in order to set up a system to manage the finer points of the LAN that I am working in. To do this we used a service known as SNMP. This stands for Simple Network Management Protocol and it is running on AD01, MGMT01, Web01 and NM01. Ad01 is still the windows core, MGMT01 is windows as well with the GUI, Web01 is running CentOS and so is NM01. The firewall is still running pfsense.
# Setup
First I went and networked web01 with an IP of 10.0.5.200 and gave it a hostname using nmtui command interface and tool.
Using the commands adduser and add a named sudo user called "yourname"
Make sure you have DNS Entries on ad01, web01, and fw01
