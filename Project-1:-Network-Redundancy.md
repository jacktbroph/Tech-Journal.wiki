# Vyos Configuration

### Set Hostname:
* `set system host-name vyos01-jack`
* DONT FORGET TO COMMIT AND SAVE!!!!
* Exit to login prompt

### Configuring Interfaces:
* Delete DHCP Interface: `delete interfaces ethernet eth0 address dhcp` (do this for eth1 as well!)
* Set the Interface's address: `set interfaces ethernet eth0 address 10.0.17.113/24`
* Set Interface Description: `set interfaces ethernet eth0 description SEC440-WAN`
* Do this for the LAN(eth1) as well

### Set Gateway and DNS:
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`

### Configure NAT and DNS Forwarding:
Configure NAT and DNS:
* `set nat source rule 10 description "NAT FROM LAN to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`

Tell fw1 to Forward DNZ Requests from DMZ:
* `set service dns forwarding listen-address 172.16.50.2`
* `set service dns forwarding allow-from 172.16.50.0/29`


