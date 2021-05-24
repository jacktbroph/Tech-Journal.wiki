These are my notes for Lab 1
***

# Setting Hostnames:

### xbuntu: 
* `hostnamectl set-hostname rw01-jack`
* `reboot` 

### Vyos:
* `set system host-name fw01-jack`
* DONT FORGET TO COMMIT AND SAVE!!!!
* Exit to login prompt

### CentOS: 
* Enter nmtui: `nmtui`
* Set System Hostname to "web01-jack"

***
# Creating Sudo Users:

### xbuntu:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

### CentOS:
* Create User: `useradd jack`
* Set Password: `passwd jack`
* Elevate User: `usermod -aG wheel jack`

***
# Setting static IP's:

### xbuntu:
* Networks Tab > Edit Connections
* Click Wired Connection 1
* In the IPv4 Settings tab:
  * Switch "Method" to "Manual"
  * Add the Address, Netmask, and Gateway for rw01
  * Add the DNS server below
  * Save

### CentOS:
* Go to nmtui: `nmtui`
* Edit a connection > choose network
* Under IPv4 Configuration:
  * Set to "Manual"
  * Add IP Address
  * Add Gateway
  * Add DNS Server
  * Click "OK"

***
# Vyos Configuration

### Configuring Interfaces:
* Delete DHCP Interface: `delete interfaces ethernet eth0 address dhcp`
* Set the Interface's address: `set interfaces ethernet eth0 address 10.0.17.113/24`
* Set Interface Description: `set interfaces ethernet eth0 description SEC350-WAN`
* Do this for the DMZ(eth1) and LAN(eth2) as well

### Set Gateway and DNS:
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`

### Configure NAT and DNS Forwarding:
Configure NAT and DNS:
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`

Tell fw1 to Forward DNZ Requests from DMZ:
* `set service dns forwarding listen-address 172.16.50.2`
* `set service dns forwarding allow-from 172.16.50.0/29`


# Configuring Apache/httpd

* Install Apache: `sudo yum install httpd`
* Enable Apache: `sudo systemctl enable httpd`
* Start Apache: `sudo systemctl start httpd`


# Adding Ports to Web01 Firewall

* Add the port: `sudo firewall-cmd --add-port=80/tcp --permanent`
* Reload the firewall: `sudo firewall-cmd --reload`


# Setting up Rsyslog

### Modify Conf File on log01:
* In the /etc/rsyslog.conf file under BOTH UDP and TCP:
  * Uncomment `$ModLoad imudp` and `UDPServerRun 514`

### Configure rsyslog client on web01:
* Create the file /etc/rsyslog.d/sec350.conf and add the following line:
  * `user.notice @172.16.50.5`