
## Commands to Navigate Modes on Switches and Routers

#### Enable
* Enable the router: `>enable`
* Once enabled, your line will start with `#`


#### Terminal Configuration Mode: 
* Enter Terminal Config Mode: `#configure terminal`
* You will know when you are in conf mode when you bar starts with `(config)#`


#### Interface Configuration Mode:
* Enter Interface Conf Mode for Fast Ethernet 0/1: `(config)#int fa0/1`
* Once in, you line should start with `(config-if)#`


## Commands For VLANs

#### Create VLANS:
* Create vlan 100: `(config)#vlan 100`
* Name the vlan "Staff": `(config-vlan)#name Staff`


#### Configure Interfaces in Ranges:
* Enter a range of interfaces: `(config)#int range fa0/4-8`
* Define the ports in the range to vlan 100: `(config-if-range)#switchport access vlan 100`


## Setting "Access" and "Trunk" Ports

* On the switch of choice, under the "Config" tab, click on the interface you want to change
* To the left there will be an box with the option to use the interface on "access" or "trunk"

