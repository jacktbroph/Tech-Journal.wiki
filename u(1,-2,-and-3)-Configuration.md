This the page for my u(1-3) configuration.

## Create New Sudo User:
* Create User: `adduser jack`
* Elevate to Sudo: `usermod -aG sudo jack`

## Set Hostname:
* `sudo hostnamectl set-hostname u(1-3)-jack`
* reboot

## Configure Routing:
* Edit the network configuration file: `sudo nano /etc/netplan/00-installer-config.yaml`
* Here are links to my configuration files. Set them accordingly:
  * [u1 Network Config File](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u1/00-installer-config.yaml)
  * [u2 Network Config File](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u2/00-installer-config.yaml)
  * [u3 Network Config File](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u3/00-installer-config.yaml)
* Apply the settings: `sudo netplan apply`
***