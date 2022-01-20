# Milestone 1
## Objective:
To setup an ESXI system and deploy a number of operational VM's to the environment.

## ESXI Configuration

To start we had to access the SuperMicro by going to https://super-ipmi10.cyber.local. The next step was to mount the vmware images for installation by going to Virtual Media->Virtual Device choosing the device and image and then going into Bios by clicking "F11" and selecting the **UEFI Virtual** CD-ROM drive and boot into the installer.
![]https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Iso%20Loaded.PNG
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Partition.PNG)

The VMWare installer will appear and as you go through it the following should be noted.
* No partitions are claimed if there are any
* The smaller of the two disks is the one we want to operate on
* The root password has to be strong

After all the choices are made and then the virtual media in the virtual storage window should be removed at this point 

After a quick reboot then the Networking will have to be done for the server. an IPV4, gateway, DNS and a DNS Suffix will be assigned. These then should be saved and the machine restarted. This will allow setup of the esxi and use of it. via https://super[x].cyber.local 

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Config%201.PNG)
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Config%20Suffix.PNG)
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Config_IP.PNGv)

## Datastore Configuration

First is to make a new VMFS and name is whatever you want for this lab it was called Datastore2-super10. Next go into the new datastore and make a folder called **ISO's** and in the folder upload the base ISO images for your vm's. For the purposes of this milestone we used pfsense and xubuntu. After it is uploaded then the images will appear in the created folder.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/m2.PNG)

## VSwitch/Internal Network Configuration

First click on the Networking bar in the Navigator.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Navigator.PNG)

The click on *Virtual Switches* and **Add Standard Virtual Switch** and provide a name and MTU value. For this milestone the Name is **350-Internal** and MTU is 1500. Then to add a port group go to Port Groups and Add Port Group. We crate one called **350-Internal** on our **350-Internal** VSwitch.

(Image)


## VM Installation

Here we will discuss the deployment of two VM's, a PFsense firewall/gateway and an Xubuntu "Management" Box.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/make%20vm.PNG)

### Pfsense

To setup up the pfsense vm first we click *Create/Register VM*. The VM for this lab was given the following specs:
* ESXI 6.5 Compatibility
* OS of Other freebsd(64 bit)
* Datastore2 Location
* 2GB of Ram
* Disk Thin Provisioning
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Datastorechoice.PNG)
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Provisopning.PNG)

In terms of networking the machine due to it being the edge device it was provided with two Network Cards(NICS):
* One was on the VM Network
* The second was on the 350-Internal network

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Netowkring.PNG)

Then the CD rom for Pfsense is applied and the installation is run. The box is rebooted and then the disk is removed by disconnecting the CD drive. Then a snapshot was made to allow for emergency rollbacks.

The box is then able to start to be configured and IP have to be assigned for both of the interfaces. This is done by hitting 2 and assigning IPs:
* WAN IP address
* WAN Gateway
* LAN IP of 10.0..17.24
* LAN DNS OFF for this milestone

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Pfsense%20config.PNG)

Then after the MGMT box is setup you can go in and assign a hostname, domain, DNS Server for the WAN, and Unblock RFC1918 Networks because we are within the private lab network still. Also provide a secure ADMIN passwords. 

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%201/Gui%20Pfsesne.PNG)

### xubuntu

Xubuntu is follow the same process for PFsense VM creation followed by the basic installation and then network as you would any other Linux box.
The values used for this milestone are as follows:
* 5GB ram
* 2 CPUs
* 30 GB Thin Disk HDD


## Reflection

Throughout this milestone the one thing I had trouble with was just the nitty gritty details of some of the steps. When I say this I mean just the order of like, taking out a an ISO from a deployed vm or installation after a reboot and not before, whenever I did it before I would have an issue of being unable to use the command line. Another trouble I had was just managing the different components that had to come together to deploy different services and integrate them together. However despite this I would say it was interesting to finally see the backend of the environment and how it operates for the service I have used for classes.

In regards of tips I would there were two major issues:
1. Double check settings and understand them before deploying
2. Be patient as some of these services take a while to deploy or operate. 