# Lab Description

In this lab we will be configuring BGP so that all pcs in and out of Foster 202 can connect to each other.

***

# Lab Notes

* Set up routing on ALL routers

## Configuring BGP:

#### Preparing BTV Router
* Set the default static route
  * `BTV-Router(config)# 0.0.0.0 0.0.0.0 192.168.2.1`

* Send default route to other Foster 202 routers
  * `BTV-Router(config-router)# default-information originate`

* In the BGP config, advertise Foster's routes:
  * `BTV-Router(config)# router bgp 3033`
  * `BTV-Router(config-router)# redistribute ospf 1`

#### Define BGP Router Instances:
* `Router(config)# router bgp 2054`

#### Identify Its Peers:
* `Router(config-router)# neighbor 192.168.1.1 remote-as 1010` (This is defining Vermont ISP as a peer)
* `Router(config-router)# neighbor 192.168.3.2 remote-as 34908` (this is defining Partner Company as a peer)
* `Router(config-router)# neighbor 192.168.4.2 remote-as 5132` (This is defining Customer Company as a peer)

#### Advertise the networks that the router is responsible for (not the .2 networks)
* `Router(config-router)# network 192.168.4.0 mask 255.255.255.252`
* `Router(config-router)# network 192.168.3.0 mask 255.255.255.252`
* (Pacific ISP is not responsible for 192.168.1.0)

***
#### Do this for Pacific ISP, Vermont ISP, PARTNEREED Company, and CUSTOMER Company.
* You do not need to advertise networks for BTV Router since you already did it at the start of the lab, but make sure you still define Vermont ISP as a neighbor.

* If this is done correctly, all PC's on all networks should be able to ping each other.

* REMEMBER: if you need to reset your bgp configurations on a router, type this command:
  * `Router(config)# no router bgp 1010` (This would reset the configuration on Vermont ISP)