## MGMT1
* Before Networking, use sconfig to turn updates to Manual
* Set Timezone to be EST
* Set the hostname to be mgmt01-aaron
* IP is 10.0.5.5
* Install AD/DS, providing a domain of michael.local
* Create a named Domain Admin and a named Domain User
## FS01
* Before Networking, use sconfig to turn updates to Manual
* Set Timezone to be EST
* Set the hostname to be fs01-michael
* IP Address is 10.0.5.7
* Joined to aaron.local
* Create a working server file share on FS01 (\fs01-aaron\kerberos-share) with a file in it called kerberos-share.txt
## WKS1
* Set the hostname to be wks01-aaron
* IP Address is 10.0.5.155
* Joined to michael.local
* Analyzing Data
* Install Wireshark on xubuntu-lan
* Start a capture on ens160
* On wks01 logout and login as local domain user
* Access fileshare and open kerberos-share.txt
* End capture on xubuntu-lan and analyze 

## Reflection