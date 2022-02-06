## Objectives:

The goal of this lab was to setup Nested virtualization and then utilize different techniques of deploying VM's. From building templates to remote OVA's to cloning machine and sys-prepping them to be deployed quickly and having them run automatically. 


## ADD DNS Entries

First step performed was going to our DNS/AD server and create 3 different DNS Entries for our Nested boxes. These are as follows:

* nested1: 10.0.17.20
* nested2: 10.0.17.30
* nested3: 10.0.17.40

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%203/new.PNG)

## Install DHCP

This is for later but A DHCP server had to be created on the AD/DNS Server. Afterwards we also went and created a DHCP zone for the range of 10.0.17.150-200. This means that we can utilize these IPS for the machines we deploy later. 

## Set the VM's to start Automatically

In the VMs we have to set them to AutoStart with the Host machine. This is done by right clicking and selecting Autostart.
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%203/Autostart.PNG)

## OVF Deployment

First we went to the webserver hosting OVF images that we can utilize such as the ESXI OVA we use for this lab. The address was  http://192.168.3.110/ova/. Then we went to MGMT and generated an SSH key and went through the Install as follows:
* Network 350-Internal
* IPV4
* Manual Assignment of address
* Hostname of Nested[#]
* The assigned IP address
* DNS Server of 10.0.17.4
* NTP Server of pool.ntp.org
* SSH Key that we generated before
* SSH Enabled
* VMFS on
* Share Hardware Mac address

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%203/VM%20OVA%20Pull.PNG)

## Create a Template

After making a VM and applying any changes you want then you can turn it into a template for future VMS to be deployed from. Here we did it with the following changes:

* Manual IP
* Deployer account
* DNS Server assigned
* Gateway Assigned
Then you can right click on the VM and then convert to a template For future use.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%203/Templete%20conversion.PNG)

## Deploy from template

To deploy from template you first create a VM customization specification which is where you will assign any variables that you deem necessary. Afterwards you go it the second tab in the Vsphere console and hit Deploy from template and then you can deploy a VM using this template as the base image. 
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%203/ne2.PNG)

## View Tasks

To view tasks you can go to the Events section in the main menu screen and then you click on events and you can see tasks such as the cloning of a VM from a template.
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%203/Deployed%20image.PNG)


## Reflection:

Overall this lab was really fun for me. It was interesting too see how multiple levels of virtualization could be applied effectively. Also it was fun learning how templates can be utilized in order to deploy images quickly. I had the main issue of just trying to find all of the different buttons and locations to perform functions as they were spread all over the place and weren't always clear.   
