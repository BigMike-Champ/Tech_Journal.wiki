This is the process for setting up the Network Management service Cacti.
1. The first step is to disable the SE linux  service. This is done by in sudo level privilege editing the file located at **/etc/sysconfig/selinux** and changing the value from SELINUX=enforcing to SELINUX=disabled. Reboot the system after saving. 
2. Then you should download the EPEL repository via the command **rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm**
3. Then  follw that up with the remi repository via the command
**wget http://rpms.famillecollet.com/enterprise/remi-release-7.rpm** I did this in the home directory. I then installed it via the command **rpm -Uvh remi-release-7.rpm**. To check my yum repositories to ensure everything I need is here sof far I used the command **yum repolist**.
4. Next we install Apache with the commands **yum install httpd htpd-devel** followed by **systemctl start httpd**
5. Next we install the SNMP tool using the command **yum install net-snmp net-snmp-utils net-snmp-libs rrdtool** and **systemctl start snmpd**
6. Next we move onto the MariaDB server
* yum install mariadb-server
* systemctl start mariadb
* mysql_secure_installation
In the installation I set a new root password, removed anon users, removed root login remote, test databases,reloaded the privilege tables
7. Next is php to do this we use the commands:
**sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm**
**yum-config-manager --enable remi-php71**
**sudo yum-config-manager --enable remi-php72**
**yum-config-manager --enable remi-php73**
8. Next I made a database dedicated to my Cacti services
I did this with the command **mysql -u root -p** and input the set root password we made earlier.
9. To set up the actual databse and db user we have to sue the commands as follows as well as these are all case sensitive. 
**create database [insert whatever db name you want];**
**CREATE USER '[whatever username you desire'@'localhost' IDENTIFIED BY '[insert password you want]';**
**grant all privileges on [database name].* to [username]@localhost ;**
**FLUSH PRIVILEGES;**
**exit**
10. Next you use the command **mysql -u root -p mysql < /usr/share/mysql/mysql_test_data_timezone.sql** to import the timezones.
11. type in mysql -u root -p to get back into the database.
12. Type in **GRANT SELECT ON mysql.time_zone_name TO [username]@localhost; followed by **flush privileges;**
13. Restart the Mariadb service **systemctl restart mariadb.service**
14. We now go to Cacti Installation
**yum -y install cacti**
then you maneuver to the cacti database file which is in **usr/share/doc/cacti-1.[whatever version is there]**
Next use the command **mysql -u root -p [database name] < cacti.sql** to import the sqlfile.
15. Next we go and edit the config file for Cacti via command **vim /usr/share/cacti/include/config.php** and modify the database details. they should be as follows.
* $database_type     = 'mysql';
* $database_default  = '[database name]';
* $database_hostname = 'localhost';
* $database_username = '[username]';
* $database_password = 'C345gDvfr@#231';
* $database_port     = '3306';
* $database_ssl      = false;
16. Next using the command **vim /etc/cron.d/cacti** you then go and uncomment the following lines
* */5 * * * *     apache  /usr/bin/php /usr/share/cacti/poller.php > /dev/null 2>&1 *
17. Next we use the command **vim  /etc/httpd/conf.d/cacti.conf** to change Change  “Require host localhost” to “Require all granted” and “Allow from localhost” to “Allow from all.”
18. We then go to change the Time Zone by using the command **vim /etc/php.ini** we put the line at the top **date.timezone = [your time Zone]** you can find the php timezones [here](https://www.inmotionhosting.com/support/website/setting-the-timezone-for-php-in-the-phpini-file/)


19. Next we restart the apache, MariaDB and SNMP services. Commands are 
**systemctl restart httpd.service**
**systemctl restart mariadb.service**
**systemctl restart snmpd.service**
20. Next ther firewall has to be configured in order to work
**firewall-cmd --permanent --zone=public --add-service=http**
**firewall-cmd --reload**
21. Go to thw WKS01 and then navigate to http://Your-Server-IP/cacti begin the install.
22. Install settings as needed.
# Install Thold Plugin
1. move to the cacti plugins folder.
on my system it was **/usr/share/cacti/plugins**
and then you download the thoold data via the command
**git clone -b master https://github.com/Cacti/plugin_thold.git**
Then I renamed the file in order to deploy it via the command **mv plugin_thold thold**
Then you go to the login in the web browser, go to settings, plugins and then enable the plugin.
