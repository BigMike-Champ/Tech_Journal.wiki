For this project I was setting up the app red mine. For this app I used a .yml file to load it using MYSQL for a database and the REDMINE for thew application software. To run this I used Docker-compose with a file I called stacker.yml. This file has the contents and setting of:
* version: '3.1'

* services:

*   redmine:
*     image: redmine
*     restart: always
*     ports:
*       - 8080:3000
*     environment:
*       REDMINE_DB_MYSQL: db
*       REDMINE_DB_PASSWORD: Password123

*   db:
*     image: mysql:5.7
*     restart: always
*     environment:
*       MYSQL_ROOT_PASSWORD: Password123
*       MYSQL_DATABASE: redmine


I compiled it with the command docker-compose -f stacker.yml up and then ssh from my mgmt01-michael box into the docker01-michael box to allow me to open the port up on the firewall with the command 
**sudo ufw allow 8080/tcp** Then I got to the app via the browser on MGMT01-michael by going to http://docker01-michael:8080.