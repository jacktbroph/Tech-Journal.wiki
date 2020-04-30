* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Create named sudo user “bob”

* `useradd bob` → adds user bob
* `passwd bob PASSWORD` → sets password for bob
* `usermod -aG wheel bob` → elevates user bob to sudo
* Login as bob

***

## Configure network settings and hostname

* Open nmtui menu → `sudo nmtui`
* Set IP config to manual
* Set IP Address: `172.16.1.10/24`
* Set Gateway: `172.16.1.2`
* Set DNS servers
  * Primary: `172.16.1.12`
  * Secondary: `8.8.8.8`
* Change system hostname to "DHCP1"
* Reboot

***

## Join to Domain

* Install Packages: `sudo yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`

* Open nmtui `nmtui`
* Change DNS Addresses to:
  * Primary: `172.16.1.12`
  * Secondary: `172.16.1.13`
* Change the Search Domain to bob.local
* Join the realm: `sudo realm join bob.local`
* Enter password
* To test for success: `realm list`

***

## Setting up DHCP service

* Elevate to superuser with `sudo -i`
  * Enter password
* Install DHCP services with `yum install dhcp -y`
* Edit /etc/dhcp/dhcpd.conf

![image](https://user-images.githubusercontent.com/60084086/80745286-0fca7f00-8aee-11ea-8381-0ad5ae02a739.png)
* start and enable DHCP services with `systemctl start dhcpd` and `systemctl enable dhcpd`
* Allow dhcp through the firewall and reload with `firewall-cmd --add-service=dhcp --permanent` and `firewall-cmd`
* Exit sudo mode with `exit`

***

## Resources:
* https://www.linuxtechi.com/integrate-rhel7-centos7-windows-active-directory/ → join to domain 
* https://www.tecmint.com/install-dhcp-server-in-centos-rhel-fedora/ → DHCP 