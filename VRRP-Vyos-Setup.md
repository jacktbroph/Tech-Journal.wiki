## Setup VRRP
* `set high-availability vrrp group wangroup8 vrid 158`
* `set high-availability vrrp group wangroup8 interface eth0`
* `set high-availability vrrp group wangroup8 virtual-address 10.0.17.108/24`

## Set Priority:
* `set high-availability vrrp group wangroup8 priority 100`

## Sync Groups:
* `edit high-availability vrrp`
* `set sync-group MAIN member wangroup8`
