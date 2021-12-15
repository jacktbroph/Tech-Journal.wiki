# Notes

## Topic Description
* This project deals with the problem of unsecure connections between two different devices on the network. The plan is to implement a VPN style service to secure these communications.

## The Problem (Pre)
* The connection between the exterior of the network (xUbuntu-WAN) and the interior (in this case xUbuntu-LAN) can possibly be piggybacked without a secured connection.

## The Solution (Post)
* The solution to the problem proposed would be to create a secure tunnel between the two using some type of VPN or tunneling service, in this case we will be using the ZeroTier VPN service.

## Configuring Zerotier:

* Download ZeroTier on xubuntu-wan:
  * `curl -s https://install.zerotier.com | sudo bash`

* Add xubuntu-wan and xubuntu-wan to the ZeroTier network:
  * On xubuntu-wan: `sudo zertier-cli join 12ac4a1e716bbc39`

