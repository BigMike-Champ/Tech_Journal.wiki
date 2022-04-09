## Installing Datacenter

We utilized the same ipmi box we used for the ESXI to install the datacenter iso. We used a USB with UEFI into our designated box and then installed and rebooted the box. Afterwards I went through the setup by hitting **'f11'** and then selecting the UEFI disk.

![image](https://user-images.githubusercontent.com/54716786/162533776-9299a7e5-0b32-4bcb-b69c-e9367c957b2f.png)

After the disk is selected you have to delete all extra partitions then select Datacenter 2019 gui and then install as you would any other windows.

## Hyper V

The first thing we do is enable Remote Server and then install Hyper-V tools by going to Roles and feature and installing Hyper-V on the server. Everything should be default except for Ethernet 8, Live Migrations should be checked. Finish the install and then let it install.

![image](https://user-images.githubusercontent.com/54716786/162542456-7547dd98-9f44-4087-9d88-044278c3d2ce.png)

After the setup, go to the Hyper-V Manager, right-click your server and then click Virtual Switch Manager. In the virtual switch manager, add a HyperV-WAN for the WAN network, and a LAN-Internal as the internal network.

![image](https://user-images.githubusercontent.com/54716786/162546630-d7a9f91c-b111-46fa-aeb9-8419b359bf78.png) 

## WAC

Follow the process located [here](https://github.com/BigMike-Champ/Tech_Journal/wiki/Windows-Admin-Center#installing-wac)

![image](https://user-images.githubusercontent.com/54716786/162533735-69ba6d34-465f-46db-b044-e0bef9e06485.png)

To access WAC you have to connect to your https://ip:6516. To update go to the server, extension then click on it and hit update.

## Creating VM's:

### PFsense:

We created a Pfsense with the following specs:

- Lan Interface
- Wan Interface
- Generation 1
- 2 GB memory
- Isolation mode Default

To do this go to the Virtual Machines Extension, select Add, and choose your settings




![image](https://user-images.githubusercontent.com/54716786/162544952-d03f9718-0221-422e-b5a7-f6ae11f2888b.png)

![image](https://user-images.githubusercontent.com/54716786/162544979-0b25290f-6858-4cc3-b220-705610b22fb5.png)


After the initial setup I followed the same steps as [here](https://github.com/BigMike-Champ/Tech_Journal/wiki/Milestone-1#pfsense)

I just replaces the Ip's with the Ips I used from previous labs as they were unnecessary and were free. 
### Windows 11:

First we download the image for the Windows 11 VM(hyper-V). After that we extract the files then in UAC we click:
- Add
- Import
- Select folder where the VM is and has been extracted
- Click Create a Unique ID and the Default location for a new location.

![image](https://user-images.githubusercontent.com/54716786/162587136-189f0561-611a-4dd9-8502-935cb39b925d.png)

After a bit the VM will load and then we will be able to set the following in the edit section:

- Ram: 4GB
- Network: LAN

and then you should have a fully networked Windows 11 Instance!

![image](https://user-images.githubusercontent.com/54716786/162587671-78bba808-d4fa-46f2-96b6-9161052f659c.png)

## Reflection

Hyperv Was an interesting tool. It was relatively simple to setup and use however it also definitely appeared to not be as focused on vcenter however it was more fleshed out and complete than Openstack. 

