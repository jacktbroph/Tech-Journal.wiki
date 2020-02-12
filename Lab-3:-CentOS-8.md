# Lab Description
In this lab we are configuring CentOS 8.

***
# Lab Notes
* Set VM Network Adapter to LAN
* Default CentOS Login: root/Ch@mpl@1n!20
* Test-jack IP Address: 10.0.5.123
* Disable remote root ssh access by opening the /etc/ssh/sshd_config' file via nano or vi and change 'PermitRootLogin yes' to 'PermitRootLogin no' and uncomment the line. Also add the line 'AllowUsers jack'
## NMCLI Commands
* View Connections: 'nmcli connection'
* Change IPv4 Address: 'nmcli con mod <interface> ipv4.addresses <Address/subnet>'


***
# References

***
# Topics/Terms for the Week
