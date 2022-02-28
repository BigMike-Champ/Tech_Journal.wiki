## Milestone 6
 
## Summary

This lab was about adding an NFS datastore and integrating it into our environments. 

### SMB Share

The way I connected to my SMB shared folder was by using the CIFS utility to mount it to my xubuntu drive. The following commands were utilized:
```
sudo apt-get install cifs-utils
mkdir super10
sudo mount -t cifs -o user=super10,vers=1.0 //192.168.3.10/super10 super10
```
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/CommandSMb.PNG)

Afterwards you need to authenticate by putting your password in and then your network drive should be visible. 

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/Deliverable1.PNG)

### NFS Share

First we must log into Vcenter as an Admin then got to:
* Datastores
* right click and select Storage/New Datastore

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/NFS1.PNG)

Next we have to got through the following process:
- NFS
- NFS 3
- Name: synology-super10
- Folder: /volume1/super10
- Server: 192.168.3.10
- Hosts: super10.michael.local
- Check summary and Finish

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/Datastorenfs%20sumamry.PNG)

Now the datastore is visible and all content should be accessible.
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/connectednfs%20deploy1.PNG)

### Deploy Template

To deploy an OVF template we follow the steps:
- Right Click Sys350
- Deploy OVF template
- Enter the Source URL
- Enter a Name
- Compute resource: Super10.cyber.local
- Synology-Super10
- Thin Provision
- 350-internal

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/OVFDeployment.PNG)

Then its just waiting for it to finish.

### Roles

The roles creation process is easy. Follow these steps:
- Right-click "sys350" in VMs and Template
- Make a new folder 
- New VM and Templates Folders
- Create folders named "Nested ESXi", "Production", and "rbac" folders
- In "rbac" folder create 4 more folders "alice", "bob", "charlie", and "shared-vms".

Go to AD and make 3 users name Alice, Bob and Charlie and two groups named Sys350-poweruser and sys350-restricteduser. Alice goes in Power user and the other two go in restricted user. They are now in groups but unable to do anything as we have not set permissions.

To fix this you need to do the following
- log in to VCenter with an admin account
- right click on the VM folder you want a group to have access to
- specify the domain of the user/group 
- specify the role they will have in the folder 
- Check Propagate to children so that any VMs/Folders/Templates to apply setting internally

Then you can do this to set different permissions for the Alice account or the Bob and Charlie account.

## Edit Roles

- Log in as an admin account on VCenter
- Navigate to administration 
- Navigate to Roles in access control
- Select Virtual Machine console user
- Clone and name "Virtual Machine Console User No Power" 
- Select cloned role 
- edit 
- Save
- Select folder to apply to
- Go to permissions
- Select Role
- Change role
- Propagate
- Apply


![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%206/role%20edit.PNG)

## Reflection

Overall my only issue was with connecting initially to the share because I had issues trying to mount to the management system but after that was done it honestly was smooth sailing. Really the only annoying part was the wait for the OVA deployment but it was interesting learning how network shares are employed in this fashion. 

## Security Implications of NFS v3

Through my research into the implications for security of NFSv3 is that it has issues using systems like Kerberos that allow for a more secure authentication system. The solution to this is to utilize NFS on isolated systems where they cant be accessed by external users outside the network. 

## Sources:
* https://support.zadarastorage.com/hc/en-us/articles/213024986-How-to-Mount-a-SMB-Share-in-Ubuntu
* https://www.giac.org/paper/gsec/8216/nfs-security-trusted-untrusted-environments/112913
* https://www.quora.com/Does-NFSv4-fully-correct-the-security-flaws-of-NFSv3-and-previous
