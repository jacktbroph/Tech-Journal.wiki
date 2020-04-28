* MAKE SURE CORRECT INTERFACE IS ASSIGNED TO VM ON VMWARE !!!!!

## Configure Network Settings

* `sconfig`
* In network settings, set network adapter address
  * Static
  * Set IP: `172.16.1.12`
  * Set Subnet: `255.255.255.0`
  * Set Default Gateway: `172.16.1.2`
* Set DNS Servers: 
  * Primary: `172.16.1.2`
  * Secondary: `8.8.8.8`
* Set computer name to “DC1”
* Reboot

***

## Configure AD

* Open Powershell
* Install AD → `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* Create a new Forest → `Install-ADDSForest -DomainName bob.local`
* Create a password
* Join W1 and W2 to domain (instructions on W1 and W2’s documentation pages)
