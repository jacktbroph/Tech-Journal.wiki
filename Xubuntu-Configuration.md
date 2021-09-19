This my my page for my xubuntu configuration

## Create New Sudo User:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

## Set Hostname:
* `hostnamectl set-hostname xubuntu-wan(and lan)-jack`
* reboot

## Configure Routing:
* Networks Tab > Edit Connections
* Click Wired Connection 1
* In the IPv4 Settings tab:
  * Switch "Method" to "Manual"
  * Add the Address, Netmask, and Gateway for xubuntu
  * Add the DNS server below
  * Save

