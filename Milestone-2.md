## Objective

The objective was to setup a functional Windows ADDS system with Vcenter, SSO, licensing, vsphere and DOMAIN AD integration in our environment.

## Add ISOS to Datastore

First our ESXI has to be logged into and ssh enabled via **the Host menu, then manage, services**. After this is done. After this you may move over to the MGMT box and then ssh into the esxi and head to datastore 2. The following commands will allow this to be done.


`ssh root@super10.cyber.local`

`cd /vmfs/volumes/datastore2-super10`

Then utilizing `wget` we pulled down the ISO images we needed so they could be uploaded.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/File%20ISO%20pulldown.PNG)

## ADDS/DNS Installation


### Sysprep
First we crated a VM and then gave it the following values:
* Name: 350ad-lastname 
* Compatibility: esxi 6.5
* OS: Guest OS family Windows
* Image file: Microsoft Windows Server 2019 (64-bit) from Datastore2
* Specs: 2 CPUs, 4 GB of RAM, 40 GB Thin provisioned space, 
* CD/DVD Drive Data ISO File pointing at Windows server datastore

Afterwards we set the connection to to VM Network for updates on the set up then finish. Next we bootup the CM and we wait for it to install and setup after we choose the Desktop experience 2019 for the gui and the  the defaults and add an admin password. We then will update the box as far as possible.

To setup the box I used Sconfig and went through and assigned the following values through the menu.

* Manual Updates(5)
* Remote management on
* Timezone eastern time


Then we go to install vmware tools by clicking on VM --> Guest OS --> Install VM tools and then run the installer from the disk drive 

Then the following [script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) was run as Admin and a deployer account was made and a password assigned and the sysprep was done. If it fails the first time rerun the last line of the script. After the sysprep finishes the machine will turn off. At this point we remove the the datastore iso and disconnect host device and then the network is set to 350-internal and a snapshot is taken. 

 
### ADDS/DNS Setup
The creation of a new VM means we have to network it first and this was done using sconfig and assigning the values as follows.

* 10.0.17.4 is the static IP
* 255.255.255.0 is subnet mask
* 10.0.17.2 is the gateway and DNS.
* Hostname is ad350-mike

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/Ips%20of%20ADDS.png)

Then restart the box.

For this part I referred to my past install steps located [here](https://github.com/BigMike-Champ/Tech_Journal/wiki/Routing-and-Windows-Lab).

However 2 reverse zones were made instead of 1 for dns.

## Vcenter Install

First switch the DNS of MGMT To be 10.0.17.4 so it can resolve hostnames. Next back on MGMT we mounted the vcenter installer to the DVD Drive and then went to `/media/champuser/VMware VCSA/vcsa-ui-installer/lin64` and ran the command:

`./installer`

Next a window will pop up and we have to install as follows by first default the first 2 windows and then go and set the following values: 
* ESXI host - super10.michael.local
* Https 443
* User/password is ESXI root pass
* Accept cert
* Vm name vcenter
* root password
* Small deployment size
* Storage default
* Datastore2
* Thin disk mode
* NEtwork 350-Internal
* Ip address 10.0.17.3
* Mask /24
* Gateway 10.0.17.2
* DNS 10.0.17.4
* Wait

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/Install%20of%20Vm.png) 

After a bit stage 2 will start and set NTP servers to be pool.ntp.org and then add SSO Domain, vsphere.local and then set an admin/pass don't join CEIP and then run install and wait. Afterward update through vcenter.michael.local:5480 and hit update via checking CDROM and URL and choose most recent available and install. Now wait

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/Vcenter%20load.PNG)

After a bit you can log in as administrator@vsphere.local and now we need to make a datacenter. Make  anew datacenter by right clicking our vcenter.michael.local and click make new and name is sys350.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/Datacenter%20creation.PNG)

We then add super10 as a host and by clicking on the datacenter and add host and add super10.michael.local as the host name and then the root creds. The licenses currently are eval but soon we will update that to new real ones. 

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/Datacenter%20assign.PNG)

Next you need to manage your licenses at the top (red bar at the top of the vcenter webpage). Next click Add, then do the following:
* Add vcenter license first 
* name the license "vcenter-sys350"
* Finish
* Go to Assets and select vcenter.michael.local
* click assign license
* select vcenter-sys350 and then OK.

Repeat above for vsphere but change the name to super10 license and set the license to be on super10.michael.local 

## SSO Integration

To complete this lab we will need to domain join our SSO service and allow it to access AD. First we have to log into our AD server and ensure it is utilizing NTP as the time service. This can be done by typing the following:

`w32tm /query /source`

To assign it to **pool.ntp.org** the following command should be used:

`w32tm /config /syncfromflags:manual /manualpeerlist:"pool.ntp.org" /update`

Next log back into VCenter as Administrator@vsphere.local go to VCenter and into the Administration panel where in the configuration go to SSO and join the domain. Put the domain Name in and valid domain admin credentials. The reboot vcenter and log back in and go to Identity source and set to Integrated windows Auth. Afterwards the source should be set to default by hitting "Set as Default". Finally add the domain admin group to group administrators and save.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%202/SSO%20admins.PNG)

Then we can log back in after a logout as a domain admin account on michael.local!

# Reflection:

In terms of understanding what I was doing it was fairly straightforward with minimal issues of forgetting command and the order of operations for performing certain tasks. The main issue was the waiting, which at times was painful and made me reconsider the need for installation and wanting to just cry a little. However in the work that I would do it was fun and I learned finally what goes into operating an environment similar to whet we have at champlain.