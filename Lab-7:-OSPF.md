# Lab Description

In this lab we will be configuring OSPF so that both laptops can ping each other.

***

# Lab Notes

## Setup:

* Configure Routing information for all routers
(don't forget “no shutdown” after configuring each interface)

* Configure IP settings and Def. Gateway for both PC’s



## Configuring OSPF:

#### On East Router:
* Create OSPF Instance:
  * `East-Router2(config)# router ospf 1`

* Add all Directly Connected Networks:
  * `East-Router2(config-router)# network 10.4.1.20 0.0.0.3 area 0`
  * `East-Router2(config-router)# network 10.4.20.0 0.0.0.255 area 0`

#### Do this for all routers on the network (use the network assignment table to see what networks are directly connected to each router)
* If it is done correctly, both PC's should be able to ping each other

* REMEMBER: if you need to reset OSPF configuration on a router, type this command on said router:
  * `Router(config)# no router ospf 1`



