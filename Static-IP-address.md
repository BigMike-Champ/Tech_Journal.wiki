The steps to set up a Static Ip address via the Nmtui method in Cent OS are:
1. Login to the DHCP box
2. Run command for nmtui('nmtui')
3. Select the desired internet port to alter
4. Set port to Manual IP
5. Input the desired specifications for the Address, Gateway, DNS Server, and Domain
6. Hit Ok
7. You have the ability to change the Hostname as well 
8. Restart the box
9. Bam done

Command Line Method:
1. type ifconfig and see the Current settings
2. Go to ifcg-ens192
3. Open the file in either VIM or NANO
4. edit the key = value pairs
   BOOTPROTO=none
   ONBOOT=yes
   IPADDR=10.0.5.200
   PREFIX=24
   GATEWAY=10.0.5.2
   DNS1=10.0.5.5
   DOMAIN=example.local
5. Restart
