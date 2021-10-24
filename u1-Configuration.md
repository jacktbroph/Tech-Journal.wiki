This my my page for my u1 configuration.

## Create New Sudo User:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

## Set Hostname:
* `hostnamectl set-hostname u1-jack`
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