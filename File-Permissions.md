To create a group in CentOS you need to use the groupadd command to create a new group, to add users to the groups you need to use the usermod command with the -g tag and the group and profile. 
It would look like this:
usermod -g (group) (user)
Then we had to adjust the directory privileges which was a confusing process. We had to use the chmod command with the permissions in each so that we could have everyone do what they should for all the directories and files. 
{chmod options permissions file name} is the syntax for the command.
The permissions possible are RWX which have a value of 421, respectively. This means that if I wanted to give all groups(Owner Group Other) complete control I would type in 
"chmod 777 filename"