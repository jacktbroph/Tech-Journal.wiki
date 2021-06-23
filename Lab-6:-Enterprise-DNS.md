# Notes
***

## Create fw-mgmt LAN-to-MGMT rule to allow destination UDP for mgmt01:
* `set firewall name LAN-to-MGMT rule 4 action accept`
* `set firewall name LAN-to-MGMT destination address 172.16.200.11`
* `set firewall name LAN-to-MGMT destination port 53`
* `set firewall name LAN-to-MGMT protocol udp`