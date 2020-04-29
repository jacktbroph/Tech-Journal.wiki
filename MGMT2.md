* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Create Elevated Named User “bob”

* `sudo i` → elevate to root
* `adduser bob` → add new user bob
* `passwd bob PASSWORD` → set password for bob
* `usermod -aG sudo bob` → elevate bob to sudo

***

## Configure Networking Using netplan

* `sudo nano /etc/netplan/01-netcfg.yamls` → Create new netconfig.yaml file
![image](https://user-images.githubusercontent.com/60489734/80636749-ec3f0000-8a2b-11ea-982e-19753f7a0042.png)

* REMEMBER: use spaces in the YAML config file, not tabs
* `sudo netplan apply` → applies netconfig settings
* Test with pings to internet and other servers on network

***

## Set Hostname

* `sudo hostnamectl set-hostname MGMT2`
* `sudo nano /etc/hosts` (change “ubuntu” to MGMT2)
* `sudo nano /etc/cloud/cloud.cfg` (change “preserve_hostname” from FALSE to TRUE)
* Reboot


