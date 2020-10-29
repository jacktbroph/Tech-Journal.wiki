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
  * `BTV-Router(config-router)# redistribute ospf 1`

#### Define BGP Router Instances:
* On Pacific ISP Router:
  * router bgp 1

#### Identify Its Peers:
*