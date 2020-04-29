* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Configure Network Settings 

* Enter network config interface: `sconfig`
* Set network adapter address: 
  * Set IP: `172.16.1.17`
  * Set subnet: `255.255.255.0`
  * Set Default Gateway: `172.16.1.2`
* Set DNS Servers:
  * Primary: `172.16.1.12`
  * Secondary: `172.16.1.13`
* Set computer name to “DFS1”
* Reboot

*** 

## Joining to Domain

* Run Powershell
* Add computer to domain: `add-computer –domainname bob.local -Credential bob\administrator -restart -force`
* After restart, log back in as bob\administrator
