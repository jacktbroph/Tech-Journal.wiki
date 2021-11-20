# Installing MariaDB:

On u1, 2, and 3:
* Install MariaDB Servers: `sudo apt install mariadb-server`
* Configure Security: `sudo mysql_secure_installation`

***

# Setting up Database Redundancy with Galera:
Reference: https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mariadb-on-ubuntu-18-04-servers

## Configure Galera Nodes:

* Create a Galera configuration file: `sudo nano /etc/mysql/conf.d/galera.cnf`
* Below are links to my Galera config files for u1-3, configure accordingly making u1 the first node:
  * [u4 Galera conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u4/galera.cnf.copy)
  * [u5 Galera conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u5/galera.cnf.copy)
  * [u6 Galera conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u6/galera.cnf.copy)

## Start the Cluster:

* Stop the MySQL service on all three machines: `sudo systemctl stop mysql`
* Bring up the first node (u1): `sudo galera_new_cluster`
* Test the node: `mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"`
* Bring up the second node: `sudo systemctl start mysql`
* Test the node
* Bring up the third node: `sudo systemctl start mysql`
* Test the node



