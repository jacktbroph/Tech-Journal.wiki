# Lab Description
For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

***



# Configure Router Interfaces:

(Refer to Lab 5-1 for config commands)

#### On Router 1:

* FastEthernet 0/0 IP/Netmask: `192.168.0.1 255.255.255.0`

* Serial 0/0/0 IP/Netmask: `30.0.0.1 255.0.0.0`

#### On Router 2:


* FastEthernet 0/0 IP/Netmask: `20.0.0.1 255.0.0.0`

* Serial 0/0/0 IP/Netmask: `30.0.0.2 255.0.0.0`


# Configure Routing:

#### On Router 1: 

* Set Default Route to Router 2:
  * `ip route 0.0.0.0 0.0.0.0 30.0.0.2`

# Configure PAT on Router 1:

#### Define Inside/Outside interfaces:

* FastEthernet 0/0: Inside

* Serial 0/0/0: Outside

#### Make "test" Address Pool for the Public IP for 192.168 client use:

* `R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

#### Make an access-list that defines which internal IP's can use the Public IP pool test:

* `R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`

#### Assign pool and access rule:

* `R1(config)#ip nat inside source list 1 pool test overload`

# Verify PAT:

* On R1, type this command:
  * `R1#show ip nat translations`

# Using Simulation Mode

* By going into simulation mode in the bottom right, you can view the processes packet-by-packet

