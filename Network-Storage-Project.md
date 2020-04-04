Jack Brophy and Kabien Gardner
SYS-265
Network File System
Spring 2020
Group 1.8

***

# Lab Documentation

## IP Addresses
* FW01:
  * WAN IP: [10.0.17.2/24]
  * WAN Upstream: [10.0.17.2]
  * LAN IP: [10.0.5.2/24]
* WKS01 IP: [10.0.5.15]
* SRV01 IP: [10.0.5.10]
* CENT01 IP: [10.0.5.20]
* NFS01: [10.0.5.5]

***

## Machine Configurations
* Renamed hostnames and established internet connection for SRV01 with IP x.x.5.10/24, password made
* WKS01 → x.x.x.15/24, hostname change, password made
* CENT01 → x.x.x.20/24, hostname change, user “bob” created and elevated to sudo
* NFS01 network configuration
  * Privileged user “bob” created
  * IP:	10.0.5.5/24
  * Sudo nano /etc/netplan/01-netcfg.yaml → Create new netconfig.yaml file
  ![image](https://user-images.githubusercontent.com/60489734/78414434-f8c96780-75e9-11ea-83ba-b0ca13a9309b.png)
  * REMEMBER: use spaces in the YAML config file, not tabs
  * Sudo netplan apply → applies netconfig settings 
  * Test with pings to internet and other servers on network
  * Set hostname:
    * Sudo hostnamectl set-hostname NFS01
    * Sudo nano /etc/hosts (change “ubuntu” to NFS01)
    * Sudo nano /etc/cloud/cloud.cfg (change “preserve_hostname” from FALSE to TRUE)
    * Reboot





