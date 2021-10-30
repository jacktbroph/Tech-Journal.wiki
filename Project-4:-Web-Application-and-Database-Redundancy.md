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


## Setting up MariaDB Redundancy with Galera:

#### Configure Galera Nodes:

* Create a galera configuration file: `sudo nano /etc/mysql/conf.d/galera.cnf`
* Below is a link to my Galera config files for u1-3, configure accordingly making u1 the first node:
  * u1 Galera config
  * u2 Galera config
  * u3 Galera config

#### Allow MySQL and Galera Through Firewall:

On u1, u2, and u3:
* sudo ufw allow 3306,4567,4568,4444/tcp
* sudo ufw allow 4567/udp
* sudo ufw allow enable

#### Start the Cluster:

* Stop the MySQL service on all three machines: `sudo systemctl stop mysql`
* Bring up the first node (u1): `sudo galera_new_cluster`
* Bring up the second node: `sudo systemctl start mysql`
* Bring up the third node: `sudo systemctl start mysql`



