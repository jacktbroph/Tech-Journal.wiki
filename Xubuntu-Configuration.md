This my my page for my xubuntu configuration. This configuration will be used for both xubuntu-wan as well as xubuntu-lan with the exception of having different IP addresses.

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
***

## Set Up arp:
* Install net tools: `sudo apt install net-tools`
* Use arp: `arp -a`