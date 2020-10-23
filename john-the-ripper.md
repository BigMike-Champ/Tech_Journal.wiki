Source: [Here](https://www.openwall.com/john/doc/EXAMPLES.shtml)

To use this tool first we have to extract the /etc/passwd and /etc/shadow files from the target system. I did this with ssh([Guide](https://www.cyberciti.biz/faq/how-to-disable-ssh-password-login-on-linux/))

Then I ran the command as sudo 
**unshadow passwd_file shadow_file > outputted_file**
**john outputted_file**

After a little bit I went back and did after stopping John the ripper the following command:
**sudo john --show outputted_file** 