This the page for my u(1-3) configuration.

## Create New Sudo User:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

## Set Hostname:
* `hostnamectl set-hostname u(1-3)-jack`
* reboot

## Configure Routing:
* edit the network configuration file: `sudo nano /etc/netplan/00-installer-config.yaml`

***