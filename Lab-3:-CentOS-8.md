# Lab Description
* In this lab we are configuring a new test linux machine; CentOS 8. We are going to set up CentOS Cockpit and add CentOS 8 to our domain as well as adding the Domain Admins group. We are also going to be adding the Dashboard feature to centOS Cockpit so we can monitor Web01 as well.
***

# Lab Notes
* Set VM Network Adapter to LAN
* Default CentOS Login: root/Ch@mpl@1n!20
* Test-jack IP Address: 10.0.5.234
* Disable remote root ssh access by opening the /etc/ssh/sshd_config' file via nano or vi and change 'PermitRootLogin yes' to 'PermitRootLogin no' and uncomment the line. Then add the line 'AllowUsers jack'

## NMCLI Commands
* View Connections: 'nmcli connection'
* Change IPv4 Address: 'nmcli modify ens192 ipv4.address 10.0.5.234/24'
* Reset Network: 'nmcli networking off', 'nmcli networking on'

***
# References
* "https://linuxconfig.org/rhel-8-configure-static-ip-address"
* "https://computingforgeeks.com/join-centos-rhel-system-to-active-directory-domain/"
* "https://www.server-world.info/en/note?os=CentOS_8&p=realmd"

***
# Topics/Terms for the Week
* [[Cockpit]]
* [[NMCLI]]
* [[CentOS 8]]