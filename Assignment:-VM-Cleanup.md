
## VyOS Cleanup:

!!!!!! MAKE SURE TO ADD THE NEW NETWORK ADAPTER FOR THE OPT INTERFACE TO VYOS VM IN VCENTER !!!!!!

#### Delete VRRP:
* `delete high-availability vrrp`

#### Edit Interfaces:
* Change eth1's address
  * `delete interfaces ethernet eth1 address 10.0.5.2/24`
  * `set interfaces ethernet eth1 address 10.0.5.1/24`

* Set eth2's interface
  * `set interfaces ethernet eth2 address 10.0.6.1/24`

#### Set NAT source rule:
* `set nat source rule 11 description "NAT FROM OPT to WAN"`
* `set nat source rule 11 outbound-interface eth0`
* `set nat source rule 10 source address 10.0.6.0/24`
* `set nat source rule 10 translation address masquerade`

#### Change DNS Forwarding Rules

* `set service dns forwarding listen-address 10.0.5.1`
* `set service dns forwarding listen-address 10.0.6.1`
* `set service dns forwarding allow-from 10.0.6.0/24`

## Rocky Setup:

!!!!!! MAKE SURE ROCKY VM IS SET TO THE OPT INTERFACE ON VCENTER !!!!!!

#### Network Configuration:
* Go to nmtui: `sudo nmtui`
* Change the hostname to `rocky01-jack`
* Change the IP address to `10.0.6.100`
* Change the default gateway and DNS to `10.0.6.1`