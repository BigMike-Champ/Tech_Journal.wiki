In this lab we were setting up an environment that had a windows box, active directory box, and a remote management box currently. The windows box is running windows 10, the Active directory box is running windows active directory core, while the management box is using the server with GUI. All this is behind a firewall box running pfsense on it.
# Firewall
To start we set up the firewall and to do so we first cable the adapters so that the first adapter goes to WAN and the second goes to LAN. In the firewall we used Em0 as the WAN and the Em1 as LAN. Em0 is set as my IP with an [[UPSTREAM]] Gateway as 10.0.17.2 as and the Lan is set to be 10.0.5.2 and is not using DHCP from this firewall and we do not revert to [[HTTP]] or use IPv6 for either WAN or LAN. We then to test our setup went and pinged the google.com. We then go to set up the WKS to finish the setup.
# Windows Workstation
We start by cabling the Network Adapter to be connected to the LAN I then created a named admin and then proceed to turn all privacy settings off. I then went into settings and set the internet connection to have a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2(this is the fw01 LAN). Then I gave it the hostname of wks01-michael. I then opened chrome and navigated to the firewall LAN logged in with admin/pfsense. I set the firewall to have the name fw01-michael, the domain with michael.local, the DNS Server as 8.8.8.8, I unchecked block RFC1918 Private Networks and the changed the password.
# AD01- Server Core 
Next I moved to the Active Directory I cabled it to be on the LAN and then when I went in I set a new password and then proceeded to "sconfig" and set the box to have an IP as 10.0.5.5, have a Netmask of 255.255.255.0, to have a Gateway of 10.0.5.2, and a DNS of 10.0.5.2, and the windows update to be Manual and the computer name to be ad01-michael. I then invoked [[powershell]] by typing in powershell. Then I used the command
## Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
## Install-ADDSForest -DomainName michael.local
I then went back to the windows workstation and joined it to the domain.
# MGMT01
This is the server 2019 with the GUI first I cable it to the LAN as I did with all the others. I went into command prompt and used the sconfig command and assigned the the box the IP address of 10.0.5.10 the gateway to be 10.0.5.2 the DNS to be 10.0.5.5 and the hostname to be mgmt01-michael. I then joined the domain by going into the settings computer properties and then adding the box to the domain I then rebooted and logged in as a domain user and not a local user. I then went to features and downloaded 
* Remote Server Administration Tools
* Role administration Tools
* AD DS and AD LDS Tools
* DHCP Server Tools
* DNS Server Tools
* File Services Tools
Then at the Top left I added ad01 as a managed server.
# Domain Users
I then went into Active directory users and made a user account and a Domain Admin account
# DNS
I went into DNS and made a zone for the 10.0.5 network by going into DNS Manager and then opened the domain, forward lookup zones. then made a new one.
I then created an A and PTR record in reverse lookup zones for fw01 and ad01 and mgmt01.
 