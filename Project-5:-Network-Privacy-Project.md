# Notes

## Topic Description
* This project deals with the problem of unsecure connections between two different devices on the network. The plan is to implement a VPN style service to secure these communications.

## The Problem (Pre)
* The connection between the exterior of the network (xUbuntu-WAN) and the interior (in this case xUbuntu-LAN) can possibly be piggybacked without a secured connection.

## The Solution (Post)
* The solution to the problem proposed would be to create a secure tunnel between the two using some type of VPN or tunneling service, in this case we will be using the ZeroTier VPN service. The ZeroTier service provides security by requiring authorization for any machines that attempt to join.

***

## Configuring Zerotier:

#### Create a ZeroTier Network:
* Go to the ZeroTier Website and make an account:
* Go to the 'Networks' page and create a new network titled 'SEC-440-Group-1`
* Keep all of the defaults and click 'save'
* View the new network and go to the 'Basics' tab:
  * In this tab, there should be a code, this code will be used in order by our machines to join the network


* Download ZeroTier on xubuntu-wan and xubuntu-lan:
  * `curl -s https://install.zerotier.com | sudo bash`

* Add xubuntu-wan and xubuntu-lan to the ZeroTier network:
  * On xubuntu-wan: `sudo zerotier-cli join 12ac4a1e716bbc39`

* Once a machine uses the code to connect to the network, they will need to be authorized by the admin via the website before they are able to join.
* On the Zerotier website:
  * Go to the SEC-440-Group-1 network and scroll down to the 'Members' tab
  * There will be a section that contains all systems that have attempted to join using the network code
  * Click the checkbox next to the machines that you want to have access to the network, Once this is done those machines will all be able to connect with each other via the new ZeroTier Network.
  * Be sure to name the machines that you approve for the network.

## Testing
* Both systems joined to the ZeroTier VPN should have a new ip address allocated to the VPN ( Wan: 192.168.195.130, Lan: 192.168.195.126)
* Using this IP in communication between the two systems will use the VPN too tunnel between the systems, `ssh jack@192.168.195.1[26/30]`
* Using this service we can implement firewall rules to block SSH attempts from any other ips outside of the VPN's network ip

***

### Addresses and Information:

* SEC-440-Group-1 Join Code: `12ac4a1e716bbc39` (NOTE: Systems must still be authorized even if they use this code)
* New xubuntu-wan ZeroTier Network Address: `192.168.195.130`
* New xubuntu-lan ZeroTier Network Address: `192.168.195.126`
