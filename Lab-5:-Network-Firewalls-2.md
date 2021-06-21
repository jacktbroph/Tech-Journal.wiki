# Lab 5 Notes

## Configure Proxy01 to send logs to Log01:
* Create file `/etc/rsyslog.d/sec350.conf`
* In this new file, add these two lines:
  * `user.notice @172.16.200.10`
  * `authpriv.* @172.16.200.10`

## Disallow Remote Root Login on Proxy01:
* Edit the file `/etc/ssh/sshd_config`
* Under the "Authentication" section:
  * Uncomment `#PermitRootLogin` and replace the `yes` with `no`

## Create DMZ-to-WAN Rule to Allow Web01 to Update Network Time:
* `set firewall name DMZ-to-WAN rule 10 action accept`
* `set firewall name DMZ-to-WAN rule 10 destination port 123`
* `set firewall name DMZ-to-WAN rule 10 protocol udp`
* `set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3`

## Allow Established Traffic From WAN to DMZ:
* `set firewall name WAN-to-DMZ rule 1 action accept`
* `set firewall name WAN-to-DMZ rule 1 state established enable`

## Create LAN-to-DMZ Rule to Allow Proxy:
* `set firewall name LAN-to-DMZ rule 20 action accept`
* `set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4`
* `set firewall name LAN-to-DMZ rule 20 destination port 3128`
* `set firewall name LAN-to-DMZ rule 20 protocol tcp`