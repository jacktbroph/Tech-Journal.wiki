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

