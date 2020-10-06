# Lab Description
In this lab, we will be using Champlain and the CNCS labs as an example for implementing NAT.

***

# Lab Notes

## IP's and Gateways for PC's and Servers

### Foster:

* Foster PC1:
  * IP: `192.168.3.3`
  * Netmask: `255.255.255.0`

* Foster PC2:
  * IP: `192.168.3.4`
  * Netmask: `255.255.255.0`

* Foster Gateway:
  * `192.168.3.2`

### Ireland:

* Internal SRV:
  * IP: `192.168.7.3`
  * Netmask: `255.255.255.0`

* Pub Web SRV:
  * IP: `192.168.7.4`
  * Netmask: `255.255.255.0`

* Ireland Gateway:
  * `192.168.7.2`

### Skiff:

* Skiff PC1:
  * IP: `192.168.1.3`
  * Netmask: `255.255.255.0`

* Skiff PC2:
  * IP: `192.168.1.4`
  * Netmask: `255.255.255.0`

* Skiff Gateway:
  * `192.168.1.2`

### Burlington Telecom Server:

* Server-PT:
  * IP: `153.104.18.X`
  * Netmask: `255.255.255.0`

* BT Server Gateway:
  * `153.104.18.X`

***

## Configure PAT

### Define Inside and Outside Interfaces

* On CC Border Router:
  * Set FE 0/0 as "inside"
  * set FE 0/1 as "outside"

### Create Address Pool

* On CC Border Router type this command:
  * `ip nat pool test 219.93.144.20 219.93.144.20 netmask 255.255.255.0`

### Create Access List

* On CC Border Router type this commands:
  * `access-list 1 permit 192.168.3.0 0.0.0.255`
  * `access-list 1 permit 192.168.1.0 0.0.0.255`

### Assign Pool and Access Rule

* On CC Border Router type this command:
  * `ip nat inside source list 1 pool test overload`