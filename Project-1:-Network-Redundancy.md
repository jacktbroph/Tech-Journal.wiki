# Vyos Configuration

### Configuring Interfaces:
* Delete DHCP Interface: `delete interfaces ethernet eth1 address dhcp`
* Set the Interface's address: `set interfaces ethernet eth0 address 10.0.17.113/24`
* Set Interface Description: `set interfaces ethernet eth0 description SEC350-WAN`
* Do this for the DMZ(eth1) and LAN(eth2) as well

### Set Gateway and DNS:
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
