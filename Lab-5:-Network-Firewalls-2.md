# Lab 5 Notes

## Configure Proxy01 to send logs to Log01:
* Create file `/etc/rsyslog.d/sec350.conf`
* In this new file, add these two lines:
  * `user.notice @172.16.200.10`
  * `authpriv.* @172.16.200.10`

## Disallow Remote Root Login on Proxy01:
* Edit the file `/etc/ssh/sshd_config`
* Under the "Authentication" section:
  * Uncomment `#PermitRootLogin` and replace the `yes` with `No`

REMEMBER TO ALLOW ESTABLISHED TRAFFIC FROM WAN TO DMZ WHEN MAKING TEMP HTTP RULE!!!!!!!!

