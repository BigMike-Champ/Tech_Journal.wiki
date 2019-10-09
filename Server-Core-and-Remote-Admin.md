In this lab we learned about Microsoft Windows Server Core Machine and how we can administer it remotely with the command line. We added it to our domain and then used the command line to set the IP, hostname, netmask, gateway, dns. We also created a security group. We also downloaded the RSAT to our AD in order to allow us more effective use of the FS machine. WE also proceeded to map the S: drive to the shared group of Sales to ensure only our created user of Alice could access it.
The steps taken were:
1. Create & Link a new [[GPO]]
* Open the Group Policy Management Application
* In the Group Policy Management Console, Right Click and Select “Create a GPO in this domain, and Link it here”
2. Configure GPO Settings
* On the GPO right click and select edit
* Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
* Right Click Drive Mappings, Select New – > Mapped Drive
* Configure Drive Mapping Properties
** General Tab Settings
** In location put the path to the share/folder you want to map a drive to.
** Select a drive letter
** Choose Update for action
** Label as: This is optional but may be beneficial for users.
* Common Tab Settings
* Select “Run in logged on users’s security context
* Select Item-level Targeting
* Click the Targeting Button
* Select New Item
* Select Organization Unit then select the OU you want to target
3. Reboot PC
I had some toruble because I had set mine to Create and also at the end forgot to restart to have the drive appear.