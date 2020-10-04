# Lab Description
For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

***

# Lab Notes

## Configure Router Interfaces:

#### On Router 1:

* `Router>enable`
* `Router#configure terminal`
* `Router(config)#hostname R1`
* `R1(config)#interface fastethernet 0/0`
* `R1(config-if)#ip address 10.0.0.1 255.0.0.0`
* `R1(config-if)#no shutdown`
* `R1(config-if)#exit`
* `R1(config)#interface serial 0/0/0`
* `R1(config-if)#ip address 20.0.0.2 255.0.0.0`
* `R1(config-if)#no shutdown`
* `R1(config-if)#exit`
