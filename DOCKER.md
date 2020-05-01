* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Create Elevated Named User “bob”

* `sudo i` → elevate to root
* `adduser bob` → add new user bob
* `passwd bob PASSWORD` → set password for bob
* `usermod -aG sudo bob` → elevate bob to sudo

***

## Configure Networking Using netplan

* `sudo nano /etc/netplan/01-netcfg.yaml` → Create new netconfig.yaml file
![image](https://user-images.githubusercontent.com/60489734/80636194-09270380-8a2b-11ea-80bb-0d0a23020855.png)


* REMEMBER: use spaces in the YAML config file, not tabs
* `sudo netplan apply` → applies netconfig settings
* Test with pings to internet and other servers on network

***

## Set Hostname

* `sudo hostnamectl set-hostname DOCKER1`
* `sudo nano /etc/hosts` (change “ubuntu” to DOCKER1)
* `sudo nano /etc/cloud/cloud.cfg` (change “preserve_hostname” from FALSE to TRUE)
* Reboot

***

### ADDS

* After domain controllers are configured
  * Change primary DNS address: `172.16.1.12`
  * Change secondary DNS Address `172.16.1.13`

***

## Disable root SSH

* Edit the sshd_config file: `sudo nano /etc/ssh/sshd_config`
* Change the value of 'PermitRootLogin' from 'yes' to 'no'
* Restart the SSH service: `sudo service ssh restart`

***

## Install Docker

* Update Existing Packages with: `sudo apt update`
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`
* `sudo apt update`
* Confirm that you are installing from the Docker repo: `apt-cache policy docker-ce`
* Install Docker: `sudo apt install docker-ce`
* Check if Docker is running: `sudo systemctl status docker`
* Add Named User to 'docker' Group: `sudo usermod -aG docker bob`
* Confirm User Has Been Added to Group: `id -nG`

*** Install Docker-Compose Package

* Install Docker-Compose Package: `sudo curl -L https://github.com/docker/compose/releases/download/1.25.4/docker-compose-* `uname -s-uname -m` -o /usr/local/bin/docker-compose`
* Set Permissions: `sudo chmod +x /usr/local/bin/docker-compose`
* Verify Installation: `docker-compose --version`



