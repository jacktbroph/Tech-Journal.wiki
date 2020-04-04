Jack Brophy and Kabien Gardner

***

# Lab Documentation

## IP Addresses
* FW01:
  * WAN IP: `10.0.17.2/24`
  * WAN Upstream: `10.0.17.2`
  * LAN IP: `10.0.5.2/24`
* SRV01 IP: `10.0.5.10`
* CENT01 IP: `10.0.5.20`
* NFS01 IP: `10.0.5.5`
* Default Gateway: `10.0.5.2`
* DNS Server: `10.0.5.2`


## Machine Configurations
* Renamed hostnames and established internet connection for SRV01 with IP x.x.5.10/24, password made
* CENT01 → `x.x.x.20/24`, hostname change, user “bob” created and elevated to sudo
* NFS01 network configuration
  * Privileged user “bob” created
  * IP:	`10.0.5.5/24`
  * `sudo nano /etc/netplan/01-netcfg.yamls` → Create new netconfig.yaml file
  ![image](https://user-images.githubusercontent.com/60489734/78414434-f8c96780-75e9-11ea-83ba-b0ca13a9309b.png)
  * REMEMBER: use spaces in the YAML config file, not tabs
  * `sudo netplan apply` → applies netconfig settings 
  * Test with pings to internet and other servers on network
  * Set hostname:
    * `sudo hostnamectl set-hostname NFS01`
    * `sudo nano /etc/hosts` (change “ubuntu” to NFS01)
    * `sudo nano /etc/cloud/cloud.cfg` (change “preserve_hostname” from FALSE to TRUE)
    * Reboot



## Firewall setup pfSense (SRV01)
* Go to 10.0.5.2/ on a browser
* Skip step 2 of wizard
* Hostname: FW01
* Primary DNS Server 10.0.5.2
* 2nd DNS: 8.8.8.8
* Uncheck ‘Override DNS’
* Skip to step 4
* Uncheck RFC1918 Block
* Skip to step 6
* Change Admin password
* Click ‘next’, reload, and finish (when reload is done)



## Installing NFS (Ubuntu server)
* Make sure you are logged into named user
* `apt-get install nfs-kernel-server -y` → install NFS server
* `dpkg -l | grep nfs-kernel-server` → check to make sure server got installed
* `mkdir shares` → have directory to share 
* `mkdir -p export/shares` → export filesystem
* `mount --bind /home/bob/shares /export/shares` → mount directory to export directory
* `sudo nano /etc/fstab`
  * `/home/bob/shares  /export/shares	none	bind  	0    0` → add to this file
* `sudo nano /etc/idmapd.conf`
  * NOTE: Make sure this file is the same on both client and server sides
  * Nobody-User = nobody → make sure this is in the file under [Mapping]
  * Nobody-Group = nogroup → make sure this is in the file under [Mapping]
* `sudo apt -get install nfs-common -y`
* `sudo apt-get install rpcbind nfs-kernel-server -y`
* `sudo nano /etc/exports`
![image](https://user-images.githubusercontent.com/60489734/78415536-5f518400-75f0-11ea-96ee-81020b09e3fb.png)
* `sudo exportfs -ra` → refreshing exports file (run command every time exports file is modified)
* `sudo service nfs-kernel-server restart` → restart nfs server

##### Resources:
  * https://help.ubuntu.com/community/SettingUpNFSHowTo
  * https://www.tecmint.com/how-to-setup-nfs-server-in-linux/


## Install NFS Client (CENT01)
* `sudo yum install nfs-utils nfs-utils-lib -y` → Install relevant nfs packages
* `sudo systemctl start nfs` → start the nfs service
* `sudo chkconfig --level 35 nfs on` → create symlink
* `showmount -e 10.0.5.5` → show available mounted directories on server
* `mkdir shares` → make directory beforehand (with the same name) to be shared into
* `sudo mount -t nfs4 10.0.5.5:/ /home/bob/shares` → mount network shared drive to local drive
* `Mount | grep nfs` → verify the drive was mounted
![image](https://user-images.githubusercontent.com/60489734/78415160-fbc65700-75ed-11ea-92bd-332377c570da.png)
* `sudo nano /etc/fstab`
  * Add the following line to the file to enable directory mounting on reboot
  ![image](https://user-images.githubusercontent.com/60489734/78416499-1e10a280-75f7-11ea-913e-fe1d7a0ca2e3.png)



## Install NFS Client (SRV01)

* On the Server Manager, go to Manage > Add Roles and Features > default/next through, picking relevant server > Features
  * Under Features, check box for “Client for NFS”
  * default/next through to install
* Open up Powershell
  * Mount.exe 10.0.5.5:/home/bob/shares W:\ → mounts the network drive to a new (arbitrary) drive letter 
![image](https://user-images.githubusercontent.com/60489734/78416604-ddfdef80-75f7-11ea-829f-78451199a7de.png)
![image](https://user-images.githubusercontent.com/60489734/78416637-1ef60400-75f8-11ea-8166-e506a4caf954.png)
![image](https://user-images.githubusercontent.com/60489734/78416607-e3f3d080-75f7-11ea-9420-70677403995f.png)

##### Resources:
  * https://www.serverlab.ca/tutorials/windows/storage-file-systems/connect-windows-server-2012-r2-nfs-shares/
  * https://computingforgeeks.com/install-and-configure-nfs-client-on-windows-10-server-2019/

***
## Testing Procedure
1) Write a file to `NFS01:/home/bob/shares`
2) Show the file on CENT01 and SRV01
3) Disconnect CENT01
4) Write another file to the /shares
5) Show the file on SRV01
6) Reconnect CENT01
7) Show that the file arrived on CENT01

***

## Troubleshooting
* MAKE SURE YOUR INTERFACES ARE SET CORRECTLY!!!
* Make sure to set up networking on all machines
* Let the pings through (windows systems)
* Export the full path on the NFS server in /etc/exports, not just the directory
  * YES: /home/user/shares
  * NO:	 /shares
* Remount your shares drive if there's a "State File Handle"
* `add-port=2049/tcp`

***

### Link to google doc documentation for the project
* https://docs.google.com/presentation/d/1iKzbQvvUvgWxcw2Qx4fbNHeFFPakiVL9kl1J6vR23eY/edit?usp=sharing