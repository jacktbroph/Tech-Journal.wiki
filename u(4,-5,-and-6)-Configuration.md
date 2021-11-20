This the page for my u(4-6) configuration.

* MAKE SURE VM'S ARE CONFIGURED ON THE LAN!!!!!

## Create New Sudo User:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

## Set Hostname:
* `sudo hostnamectl set-hostname u(4-6)-jack`
* reboot

## Configure Routing:
* Edit the network configuration file: `sudo nano /etc/netplan/00-installer-config.yaml`
* Here are links to my configuration files. Set them accordingly:
  * [u4 Network Config File](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u1/00-installer-config.yaml)
  * [u5 Network Config File](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u2/00-installer-config.yaml)
  * [u6 Network Config File](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u3/00-installer-config.yaml)
* Apply the settings: `sudo netplan apply`
***