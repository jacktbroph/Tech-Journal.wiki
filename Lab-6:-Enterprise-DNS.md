# Notes
***

## Create fw-mgmt LAN-to-MGMT rule to allow destination UDP for mgmt01:
* `set firewall name LAN-to-MGMT rule 4 action accept`
* `set firewall name LAN-to-MGMT rule 4 destination address 172.16.200.11`
* `set firewall name LAN-to-MGMT rule 4 destination port 53`
* `set firewall name LAN-to-MGMT rule 4 protocol udp`

## Create fw01-jack DMZ-to-LAN rule to allow destination udp 53 for mgmt01:
* `set firewall name DMZ-to-LAN rule 4 action accept`
* `set firewall name DMZ-to-LAN rule 4 destination address 172.16.200.11`
* `set firewall name DMZ-to-LAN rule 4 destination port 53`
* `set firewall name DMZ-to-LAN rule 4 protocol udp`

## Create fw01-jack LAN-to-DMZ rule to allow source udp 53 for mgmt01:
* `set firewall name LAN-to-DMZ rule 4 action accept`
* `set firewall name LAN-to-DMZ rule 4 destination port 53`
* `set firewall name LAN-to-DMZ rule 4 protocol udp`
* `set firewall name LAN-to-DMZ rule 4 source address 172.16.200.11`

## Change IP's in rsyslog config file to log01's hostname:
* On web01, edit the file `/etc/rsyslog.d/sec350.conf`
  * Change the IP addresses to `log01-jack.sec350.local`
* Restart rsyslog service