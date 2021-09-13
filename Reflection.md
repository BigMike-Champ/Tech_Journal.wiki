
# Lab 1 Reflection:
## Timeline:

### 8/30
* Setup Vyos1 Hostname and Password Change
* Setup Vyos2 Hostname and Password Change
* Setup Web01 Password change Hostname and Second Sudo account
* Setup LAN and WAN Ubuntu Hostname change

### 9/6
* Setup Interfaces on VYOS machines
* Setup Static routes and DNS forwarding 
* Setup NAT Source rules
* Setup Networking for Ubuntu and Web machines
*
### 9/10
* Started to figure out how to do MFA 
* Got to work with root SSH
* Setup HTTP and SSH routes through VYOS 
### 9/11
* SSH Stopped working tried to fix
* Setup VRRP rules and such
* Renetworked Boxes to use Virtual IP
* Setup MFA
### 9/12
* SSH started working again for some reason? 
* Finished Getting configs and documenting
## Interesting Things:

I found it interesting using the MFA because I found that sometimes if I had multiple accounts set up to use it on the same Centos box it would not work and would loop, or that I had to redo the setup for different accounts which was fun.

## Issues:
My Main issues were trying to remember a lot of commands, making typos in the redundancy setup so I would have to go and redo it. This caused some connectivity issues at first but after fixing them and rebooting the systems it worked again. One annoying fact was that at the end vyos decided it did not want to let connections from Wan to Lan go through for about 24 hours but it decided to work again after a bit after a few reboots.

