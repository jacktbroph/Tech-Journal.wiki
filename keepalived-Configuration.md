Source: https://www.centlinux.com/2018/08/keepalived-configure-floating-ip-centos-7.html

## On Web01 and Web02:

* `sudo firewall-cmd --zone=public --permanent --add-rich-rule='rule protocol value="vrrp" accept'`
* Install keepalived: `yum install -y keepalived`
* Create new config file:
  * `cd /etc/keepalived/`
  * `mv keepalived.conf keepalived.conf.org`
  * `nano keepalived.conf`
  * Here are links to my Web01/Web02 keepalived.conf files:
    * Web01: [Web01 keepalived.conf](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/web01/keepalive.conf)
    * Web02: [Web02 keepalived.conf](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/web02/keepalive.conf)
* Enable/start the keepalived service: `systemctl start keepalived ; systemctl enable keepalived`