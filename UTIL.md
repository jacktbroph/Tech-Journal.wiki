* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Create named sudo user “bob”

* `useradd bob` → adds user bob
* `passwd bob PASSWORD` → sets password for bob
* `usermod -aG wheel bob` → elevated user bob to sudo
* Login as bob

***

## Configure network settings and hostname

* Open nmtui menu → `sudo nmtui`
* Set IP config to manual
* Set IP Address: `172.16.1.15/24`
* Set Gateway: `172.16.1.2`
* Set DNS servers
  * Primary: `172.16.1.12`
  * Secondary: `8.8.8.8`
* Change system hostname to "UTIL"
* Reboot

*** 

## Join to domain

* Install Packages: `sudo yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`
* Open the nmtui interface with `sudo nmtui`
* Change DNS Addresses to:
  * Primary: `172.16.1.12`
  * Secondary: `172.16.1.13`
* Change the Search Domain to bob.local
* Save and exit nmtui
* Reboot 
* Join the realm: `sudo realm join bob.local`
  * Enter password
* To test for success use the command `realm list`

