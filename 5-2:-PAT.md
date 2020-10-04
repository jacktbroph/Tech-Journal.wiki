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
* `R1(config-if)#ip address 192.168.0.1 255.255.255.0`
* `R1(config-if)#no shutdown`
* `R1(config-if)#exit`
* `R1(config)#interface serial 0/0/0`
* `R1(config-if)#ip address 30.0.0.1 255.0.0.0`
* `R1(config-if)#no shutdown`
* `R1(config-if)#exit`

#### On Router 2:

* `Router>enable`
* `Router#configure terminal`
* `Router(config)#hostname R2`
* `R2(config)#interface fastethernet 0/0`
* `R2(config-if)#ip address 20.0.0.1 255.0.0.0`
* `R2(config-if)#no shutdown`
* `R2(config-if)#exit`
* `R2(config)#interface serial 0/0/0`
* `R2(config-if)#ip address 30.0.0.2 255.0.0.0`
* `R2(config-if)#clock rate 64000`
* `R2(config-if)#bandwidth 64`
* `R2(config-if)#no shutdown`
* `R2(config-if)#exit`

## Configure Routing:

#### On Router 1: 

* Set the Default Route (or Gateway of Last Resort) to Router 2:
  * `ip route 0.0.0.0 0.0.0.0 30.0.0.2`

## Configure PAT on Router 1:

#### Define "Inside" and "Outside" interfaces:

* `R1(config)#interface fastEthernet 0/0`
* `R1(config-if)#ip nat inside`
* `R1(config-if)#exit`
* `R1(config)#interface serial 0/0/0`
* `R1(config-if)#ip nat outside`
* `R1(config-if)#exit`

#### Create the Static Rule:

* `R1(config)#ip nat inside source static 192.168.0.0 30.0.0.120`

