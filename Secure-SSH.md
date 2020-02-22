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

Next we moved over to the mgmt01-michael box and installed the git windows application with everything as default from git-scm.com/download/win and then went, fired up the git-bash and followed the same cloning process as before with 
* git init
* git clone [repo url]

Then we made a mgmt01 file and pushed it and a created readme out again with he same process as before. We then moved back to the docker01 and pulled the updated git repo.
* git status
* git pull

# Hardening SSH
Next we went to make a hardened SSH file called secure-ssh.sh as well as having a directory called public-keys in order to allow for us to store the keys we create. Then I generated an [[RSA keypair]] on web01 without a passphrase located on it and then copied the public key (.pub file) to the public key directory. This was done via the commands:
* ssh-keygen -t rsa -C "sys265"
* cp ~/.ssh/id_rsa.pub

then we pushed this out to github via the same commands as before. Afterwards I moved to docker01-michael and pulled the repo again to update it. Then I went into the secure-ssh.sh and made the file which you can view on this repo. Then using ther command ./secure-ssh.sh [name] it creates the user and then copies the public key onto authorized keys in the user on docker01 and then if you go to web01 and type in ssh [user]@docker01-michael it will allow a passwordless login.