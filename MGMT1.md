* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Configure Networking and Change Hostname

* Open command line
* Set IP Address, Subnet and Default Gateway: `netsh interface ip set address “Ethernet0” static 172.16.1.14 255.255.255.0 172.16.1.2`
* Set DNS: `netsh interface ip add dns “Ethernet0 2” 172.16.1.2`
* Set secondary DNS: `netsh interface ip add dns “Ethernet0 2” 8.8.8.8 index=2`
* Change Hostname: `WMIC computersystem where caption='DEFAULT_HOSTNAME’ rename MGMT1`
* Reboot

***

## Configuring PFSense

* Go to https://172.16.1..2/ on a browser
* Skip step 2 of wizard
* Hostname: FW1
* Primary DNS Server `172.16.1.2`
* 2nd DNS: `8.8.8.8`
* Uncheck ‘Override DNS’
* Skip to step 4
* Uncheck RFC1918 Block
* Skip to step 6
* Change Admin password
* Click ‘next’, reload, and finish (when reload is done)

***

## Join to AD Domain (After ADDS has been configured on DC1)

* Open Powershell as Administrator
* Set change preferred DNS IP to DC1’s IP via command line → `netsh interface ip add dns “Ethernet0 2” 172.16.1.12`
* Type command to add computer to domain → `add-computer –domainname bob.local -Credential bob\administrator -restart -force`
* After restart log back in as bob\administrator

***

## Configure ADDS on MGMT1

* In server manager go to Manage → Add Roles and Features → Server Selection: MGMT1 → Features: add ‘Remote Server Administration Tools’ → Role Administration Tools: make sure that ‘ADDS and AD LDS Tools’, ‘DHCP Server Tools’, ‘DNS Server Tools’, and ‘File Services Tools’ are checked → Install
* On the ‘All Servers’ tab add DC1
* Through the same process add ADDS tools to DC1

***

## Create Domain Users

* On Server Manager go to Tools → Active Directory Users and Computers
* Under bob.local → Users: create the following users:
  * bob.bobinson
  * bob.bobinson-adm
* Add bob.bobinson-adm to the Domain Admins group


