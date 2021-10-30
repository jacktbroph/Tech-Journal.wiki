This is my page for Project 4: Web Application and Database Redundancy
***

## Configuration Pages
This will include the pages for my network and user configurations for the various VM's

* [[u(1, 2, and 3) Configuration]]

***

## Installing MariaDB:

On u1, 2, and 3:
* Install MariaDB Servers: `sudo apt install mariadb-server`
* Configure Security: `sudo mysql_secure_installation`


## Setting up MariaDB Redundancy:

#### Configure first Node on u1:

* Create a galera configuration file: `sudo nano /etc/mysql/conf.d/galera.cnf`
* Below is a link to my Galera config file, configure accordingly:
  * u1 Galera config



