# Notes

## The Problem (Pre)
* The connection between the exterior of the network (xUbuntu-WAN) and the interior (in this case xUbuntu-LAN) can possibly be piggybacked without a secured connection.

## The Solution (Post)
* The solution to the problem proposed would be to create a secure tunnel between the two using some type of VPN or tunneling service, in this case we will be using the ZeroTier VPN service.

## Configuring Zerotier:

* Download ZeroTier on xubuntu-wan:
  * `curl -s https://install.zerotier.com | sudo bash`
