These are my notes for Lab 3.1
***

## FW01 | Creating NAT source rule 15 for the LAN as well as DNS Forwarding

#### Create NAT rule 15:
* `set nat source rule 10 description “NAT FROM LAN to WAN”`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.150.0/24`
* `set nat source rule 10 translation address masquerade`

#### Set DNS Forwarding for LAN:
* `set service dns forwarding listen-address 172.16.150.2`
* `set service dns forwarding allow-from 172.16.150.0/24`
***


## FW-MGMT | Setting Rules

#### Set DNS Forwarding:
* `set service dns forwarding listen-address 172.16.200.2`
* `set service dns forwarding allow-from 172.16.200.0/28`
***

## Reconfigure web01 and fw01/fw-mgmt to send to new log IP

#### FW01 and FW_MGMT:
* `set system syslog host 172.16.200.10 facility authpriv level info`

#### Web01:
* Edit `/etc/rsyslog.d/sec350.conf`
* Change current IP to log's new IP
