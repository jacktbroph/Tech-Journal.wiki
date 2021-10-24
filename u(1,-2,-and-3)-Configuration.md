This the page for my u(1-3) configuration.

## Create New Sudo User:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

## Set Hostname:
* `sudo hostnamectl set-hostname u(1-3)-jack`
* reboot

## Configure Routing:
* Edit the network configuration file: `sudo nano /etc/netplan/00-installer-config.yaml`
* Here is a link to my configuration files. Set them accordingly
  * u1
  * u2
  * u3
* Apply the settings: `sudo netplan apply`
***