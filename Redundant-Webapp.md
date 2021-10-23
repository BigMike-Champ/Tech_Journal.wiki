# Installing Wordpress

On your database boxes complete the following steps

## Create Wordpress database
```
CREATE DATABASE wordpress;
```
## Grant privileges to replication user created in previous steps
```
GRANT ALL PRIVILEGES ON wordpress.* TO replication_user@%;
FLUSH PRIVILEGES;
Exit MySQL
```
## Install Wordpress and PHP

Complete the following steps on the web servers
```
wget http://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
```
Copy contents of Wordpress directory to /var/www/html 
```
sudo cp wp-config-sample.php wp-config.php
```
Grant ownership to Apache user and group 
```
sudo chown -R apache:apache /var/www/html/*
```
Change httpd configuration to allow /var/www/html overrides

Edit the section of the /etc/httpd/conf/httpd.conf file
```
AllowOverride None -> AllowOverride All
```

Install and update PHP and Wordpress dependencies
```
sudo yum install epel-release yum-utils

sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

yum-config-manager --enable remi-php73

yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd
```
Configure Wordpress
Edit /var/www/html/wp-config.php
```
/** The name of the database for WordPress */
define('DB_NAME', 'wordpress');

/** MySQL database username */
define('DB_USER', 'replication_user');

/** MySQL database password */
define('DB_PASSWORD', 'password');
Restart httpd
```

Configure SELinux to allow http comminucation with MySQL database
```
setsebool -P httpd_can_network_connect_db=1
```
systemctl restart httpd