These are my notes for Lab 3.1
***

## Creating NAT source rule 15 for the LAN as well as DNS Forwarding:

#### Create NAT rule 15:
On fw01:
* `set nat source rule 10 description “NAT FROM LAN to WAN”`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.150.0/24`
* `set nat source rule 10 translation address masquerade`

#### DNS Forwarding:

