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
* Set IP Address: `172.16.1.11/24`
* Set Gateway: `172.16.1.2`
* Set DNS servers
  * Primary: `172.16.1.12`
  * Secondary: `8.8.8.8`
* Change system hostname to "DHCP2"
* Reboot
