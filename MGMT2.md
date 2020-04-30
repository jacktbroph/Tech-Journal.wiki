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

***

## Configure Ansible

* Install Ansible
  * `sudo apt-add-repository ppa:ansible/ansible`
  * `sudo apt-get update`
  * `sudo apt-get install sshpass ansible -y`
  * `sudo apt-get install python-pip python-setuptools -y`
  * `sudo pip install wheel pywinrm pywinrm[kerberos]`
* On DHCP1 and DHCP2, Make it so user bob can elevate to root without password (Instructions are on Individual pages for DHCP1 and DHCP2)
* Create an RSA keypair with a protected private key
  * Allow bob permission to write to file: sudo chown bob /home/bob/.ssh
  * Generate Keypair: `ssh-keygen`
  * Copy Public Key to DHCP1 and DHCP2: `sudo ssh-copy-id bob@DHCP(1/2)`
* Create the following directory hierarchy and inventory file
  * `mkdir -p ansible/roles`
  * `cd ansible/`
  * `nano inventory.txt`
  * In Inventory.txt add all of the nodes(machines we want to interact with(all linux machines)
  * Confirm basic ansible connectivity: `ansible all -m ping -i inventory.txt`
* Edit the ansible hosts file: `sudo nano /etc/ansible/hosts`
* Go to the bottom of the file and add the following lines
![image](https://user-images.githubusercontent.com/60489734/80764427-b3c42280-8b0e-11ea-9c18-70e9ecface09.png)


