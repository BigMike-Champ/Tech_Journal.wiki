# Setup
This lab we used 3 new boxes called Ansible1-michael, Ansible2-michael and controller-michael. On these we used the deployer accounts which passwords I changed to be the same in order to allow for more effective communication when pushing things out. We then also set up a software know as [[Ansible]] in order to allow for more efficient and consistent network management and configuration. We also eventually wound up setting up the mgmt1 box to allow for us to use ansible with it. Controller had ubuntu on it and had the IP 10.0.5.90/24, ansible1 had centos 7 and the IP 10.0.5.91/24 and ansible2 had centos 7 and the IP of 10.0.5.92/24. I also added the DNS records to the mgmt01-micahel DNS manager service.

# Ansible Install
On Controller01-michael I then went and used the commands as follows to download and install ansible:
* sudo apt-add-repository ppa:ansible/ansible
* sudo apt-get update
* sudo apt-get install sshpass ansible -y
* sudo apt-get install python-pip python-setuptools -y
* sudo pip install wheel pywinrm pywinrm[kerberos]

To ensure deployer could elevate to sudo without using a password I maneuvered to the /etc/sudoers.d directory made a file and input the following line into it:

* deployer       ALL=(ALL)      NOPASSWD: ALL

I then genreated an RSA Keypair to allow for me to go and ssh between the controller boxes and the ansible boxes as deployer, therefore I sent the public key to the two ansible boxes. This was done with the commands:
* ssh-keygen -t rsa -C "Ansible"
* ssh-copy-id -i ~/.ssh/[keyname here] [username]@[box hostname on LAN]
* ssh-add -t 14400(This allows for passwordless ssh for 4 hours)

To test I used the command:
* ssh deployer@[box name]

Then It worked with just login info.

# Ansible Use:
I then made a new directory in my /home/deployer directory called "/ansible/roles" in order to allow for me to keep all my ansible data together. Then I made a file called "inventory.txt" and added the dns names for the managed boxes, in this case ansible1-michael and ansible2-michael. I then proceeded to test the connection via the command:
* ansible all -m ping -i inventory.txt

Using the following command I could do linux OS commands through ansible and get the output back on controller:
* ansible all [tag] [command] -i inventory.txt
(With tag being -a in my case and the command being pwd)

In the inventory.txt file I then am able to go and add tags to certain users and then proceed to only apply commands to those users via inputting "[tag]" above those users. In my ase with the tag [webmin] it worked out as:
* ansible webmin -m ping -i inventory.txt

# [[Ansible Galaxy]]
Ansible-galaxy is like dockerhub in that it has a lot of ansible services and scripts in it that we can set up.  I installed a webmin and a Prometheus service on ansible2 and 1, repsectively. 

## WebMin

First I Installed the service and made a [[YAML]] file called "webmin.yml" which is included on my github, which is the service configurations and playbook. [here](https://github.com/BigMike-Champ/Tech_Journal/tree/master/AnsibleConf/webmin)
I then ran the playbook with the command:
* ansible-galaxy install install semuadmin.webmin -p roles/
* ansible-playbook -i inventory.txt roles/webmin.yml

This then had it run and connected to the service via chrome browser on MGMT01-michael via the search of https://ansible2-michael.michael.local:10000

## Prometheus
For prometheus I downloaded the package prometheus from [here](https://galaxy.ansible.com/lrk/prometheus)
I used the command 
* ansible-galaxy install lrk.prometheus -p roles/

I then made another YAML file called prometheus.yml(located [here](https://github.com/BigMike-Champ/Tech_Journal/tree/master/AnsibleConf/prometheus) and added the configs to that as well. This service is a network monitor software and I ran the playbook after configuring it and connected via the search in MGMT01-michael chrome http://ansible1-michael.michael.local:9090 and then it connected to the interface.

# Windows Automation
I installed a script onto MGMT01-michael in order to test if windows was able to use ansible for MGMT01-michael
I used the command 
* wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1

Then as admin Powershell ran the script and allowed for me to test the connection
* Unblock-File .\ansible.ps1
* .\ansible.ps1 -Verbose

Then on controller-michael I went back into the inventory.txt file and added a group [windows] and then MGMT01-michael under it with a tag [windows:vars] with several lines underneath it, Located [here](https://github.com/BigMike-Champ/Tech_Journal/blob/master/AnsibleConf/inventory.txt) Then using the command:
* ansible windows -i inventory.txt -m win_ping --ask-pass
Logging in with the credentials of the account on MGMT01 box(michael.verdi-adm) It ran and returned if it saw the MGMT01-michael box.
Then we used win_chocolatey to do remote deployment on the MGMT01-michael box this was done by making a file in the roles folder called windows_software.yml and then adding the desired parameters to it. [here](https://github.com/BigMike-Champ/Tech_Journal/blob/master/AnsibleConf/windows/windows_software.yml)

Then I deployed the playbook via the command
* ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass
This installed the programs firefox and 7zip as well as I found that replacing the state variable to be absent instead of present allowed for more uninstall. I then installed Notepad++ by adding the line Notepadplusplus to the file and runing again. I then checked to see it worked by going to mgmt01-michael and running the command
* C:\Programdata\chocolatey\bin\choco.exe list --local-only

This then printed out installed ansible programs!