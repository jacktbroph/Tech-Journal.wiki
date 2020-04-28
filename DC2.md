* MAKE SURE CORRECT INTERFACE IS ASSIGNED TO VM ON VMWARE !!!!!

***

## Configure Network Settings

* `sconfig`
* In network settings, set network adapter address
  * Static
  * Set IP: `172.16.1.13`
  * Set Subnet: `255.255.255.0`
  * Set Default Gateway: `172.16.1.2`
* Set DNS Servers: 
  * Primary: `172.16.1.12`
  * Secondary: `8.8.8.8`
* Set computer name to “DC2”
* Reboot

## Configure AD

* Open powershell
* Install AD → `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* After restart log back in as bob\administrator
