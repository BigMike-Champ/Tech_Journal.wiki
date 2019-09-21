We secured the SSH connection by these steps:
1. SSH in as root
2. Open the /etc/ssh/sshd_config file
3. Locate the 'PermitRootLogin yes' Line
4. Change it by removing the '#' in front of it and then changing the 'yes' to 'no'
5. Save the changes and then Exit