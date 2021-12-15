
## VyOS Cleanup:

!!!!!! MAKE SURE TO ADD THE OPT INTERFACE TO VYOS VM IN VMCENTER !!!!!!

#### Delete VRRP:
  * `delete high-availability vrrp`


## Rocky Setup:

!!!!!! MAKE SURE ROCKY VM IS SET TO THE OPT INTERFACE ON VMCENTER !!!!!!

#### Network Configuration:
* Go to nmtui: `sudo nmtui`
* Change the hostname to `rocky01-jack`
* Change the IP address to `10.0.6.100`
* Change the default gateway and DNS to `10.0.6.1`
* 