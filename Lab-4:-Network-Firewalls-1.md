## LAN-to-DMZ TCP/80 rule (rule 2):

* `set firewall name LAN-to-DMZ rule 2 action accept`
* `set firewall name LAN-to-DMZ rule 2 destination address 172.16.50.3`
* `set firewall name LAN-to-DMZ rule 2 destination port 80`
* `set firewall name LAN-to-DMZ rule 2 protocol tcp`

## DMZ-to-LAN Established Connections rule (rule 3):

* `set firewall name DMZ-to-LAN rule 3 action accept`
* `set firewall name DMZ-to-LAN rule 3 state established enable`

## Create LAN-to-WAN Firewall and Link to Zones:

* `set firewall name WAN-to-LAN rule 4 action accept`
* `set firewall name WAN-to-LAN rule 4 state established enable`
* `set zone-policy zone LAN from WAN firewall name WAN-to-LAN`
* `set zone-policy zone WAN from LAN firewall name LAN-to-WAN`

## FW-MGMT Firewall Configuration:

#### Set Interfaces to Zone Policy:
* `set zone-policy zone LAN interface eth0`
* `set zone-policy zone MGMT interface eth1`

#### LAN-to-MGMT Rules:

* `set firewall name LAN-to-MGMT rule 1 action accept`
* `set firewall name LAN-to-MGMT rule 1 state established enable`
* `set firewall name LAN-to-MGMT rule 10 action accept`
* `set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10`
* `set firewall name LAN-to-MGMT rule 10 destination port 514`
* `set firewall name LAN-to-MGMT rule 10 protocol udp`
* `set firewall name LAN-to-MGMT rule 20 action accept`
* `set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10`
* `set firewall name LAN-to-MGMT rule 20 protocol icmp`

#### MGMT-to-LAN Rules:

* `set firewall name MGMT-to-LAN rule 1 action accept`

#### Set Zone-policy:
* `set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN`
* `set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT`
