## MGMT1

### Use sconfig to do the following:
* Turn updates to Manual
* Set Timezone to be EST
* Set the hostname to be mgmt01-mike
* In sconfig set the IP 10.0.5.5

### In server Manager:
* Install AD/DS, providing a domain of michael.local
* Create a named Domain Admin(michael-adm) and a named Domain User(michael)
## FS01

Use sconfig to do the following:
* turn updates to Manual
* Set Timezone to be EST
* Set the hostname to be fs01-michael
* IP Address is 10.0.5.7
* Joined to michael.local

In powershell do the following
* Create a working server file share on FS01 (\\fs01-mike\kerberos-share) with a file in it called kerberos-share.txt
* Go to the directory and use the following command

```New-Item -Path . -Name "kerberos-share.txt" -ItmeType "file"```
## WKS1
* Set the hostname to be wks01-michael
* IP Address is 10.0.5.155
* Joined to michael.local
## Analyzing Data
* Install Wireshark on xubuntu-lan
* Start a capture on ens160
* On wks01 logout and login as local domain user
* Access fileshare and open kerberos-share.txt
* End capture on xubuntu-lan and analyze 

## Reflection
Overall this lab was very easy and I had few difficulties. The main issues I had was trying to remember how to sets up a file server, share and the ADDS services. A lot of cobwebs had to be brushed off. I did find it interesting to see how kerberos works and how it authenticates before utilizing tickets to go and perform the actions it needs to.