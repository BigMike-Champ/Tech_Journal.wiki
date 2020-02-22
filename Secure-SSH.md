# Overview
In this lab we worked mainly on boxes docker01-michael and web01- michael although we did work a bit eith mgmt01-michael. This lab we worked on GIT version control management, scripting as well as SSH private keys and remote logins.

# GIT
First I went onto docker01-michael and pulled my Tech_Journal repo down. This was done with the commands which all had to be run as sudo:
* git init
* git clone [repo url]

Then I input my user and password and then the repo appeared where I was located in the system. I then created a local directory structure in the pulled repo that I would then push back up to git later. I then made fdirectories such as SYS265 and Linux/docker01 and moved all my config files into it. This included the 50-cloud-init.yaml cloud.cfg docker-compose.yml and hosts.
I then added to the ReadMEmd docker01 configs and used the following commands to push back out.
* git add .
* git status
* git config user.email [email]
* git config user.name [username]
* git commit -m "added a readme"(changes the text describing the commit)
* git push

**This process is repeated every time a change is made and needs to be committed out to GITHUB.**
Also 
* git checkout

Was used in case of file loss within a local repo clone.  