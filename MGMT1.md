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
* Under bob.local → Users: create the following users
  * bob.bobinson
  * bob.bobinson-adm
* Add bob.bobinson-adm to the Domain Admins group

***

## DNS and A/PTR Records

* On the ‘DNS’ tab go to DC1 and click DNS Manager
* Add an A and PTR record for every machine on the network
* On MGMT log out and log back in using bob.bobinson-adm@bob.local

***

## Redundant ADDS (once DC2 is joined to domain)

* On server manager add DC2 to the manager
* Install the ADDS roles and features on DC1: Add Roles and Features → Server Selection: DC2 → Features → Remote Server Administration Tools → Role Administration Tools → AD DS and AD LDS Tools → check ‘ADDS Tools’ → Install
* In the notifications tab there should be a Post Deployment Configuration. Click on Promote this server to a domain controller
* Make sure ‘Add a domain controller to an existing domain’ is checked and the domain selected is bob.local
* Hit select and enter credentials for bob.local
* Select bob.local
* Click next
* Under capabilities make sure ‘DNS’ and ‘GC’ are checked
* Create a DSRM password
* Click next on DNS Options
* Click next on Additional Options
* Click next on Paths page
* Review settings to make sure they are correct and then click next
* Wait for prerequisite check and install once finished (This may take 5-10 minutes)
* Set secondary DNS to for MGMT and other domain-joined machines to DC2's IP address: `172.16.1.13`

***

## Domain Group Policy Management

* NOTE: Make sure the Group Policy Management tools are installed on the MGMT1 server, otherwise it won’t show up for DC1/2
* Go to Server Manager → DC1 → AD Users and Computers
* Right click the domain name and add a new Group called “Workstations” with a scope of domain.local
  * Add W1 and W2 to Workstations group
* Go back to Server Manager → highlight DC1 and click the Tools tab → Group Policy Management → Forest: bob.local → Domains → bob.local
* Right click Group Policy Objects → go to New → name the GPO “Workstation RDP” 
* Right click the new GPO and go to Edit
* Follow the path Computer Configuration → Policies → Windows Settings → Security Settings → Windows Defender Advanced Firewall with Security →  Windows Defender Advanced Firewall with Security etc. 
  * Under Inbound Rules, create a new Predefined rule for Remote Desktop and allow the connection, then save the rule
  * Create another Predefined rule, this time for Network Discovery; create all the rules and allow the connection
* Click the Workstation RDP policy → go to Security Filtering on the right → click Add → add the Workstations group to the policy
* Refresh the GPO and run `gpupdate /force` on each machine

## Resources

* http://www.practicallynetworked.com/networking/manage_windows_network_settings_with_netsh.htm → How to set network config using cmd
* https://pureinfotech.com/change-pc-name-windows-10/ → How to change hostname using cmd
* https://www.petri.com/add-computer-to-domain-powershell/ → How to join domain via powershell
* https://docs.microsoft.com/en-us/windows-server/networking/branchcache/deploy/use-group-policy-to-configure-domain-member-client-computers → Group Policy Management