# Configure Virtual Floating IP Address using keepalived
Reference: https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/

### Configure keepalived:
On u(4-6): 
* Install keepalived: `sudo apt-get install keepalived`
* Create a configuration file: `sudo nano /etc/keepalived/keepalived.conf`
* Below are links to my config files, set them accordingly:
  * [u4 keepalived conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u4/keepalived.conf.copy)
  * [u5 keepalived conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u5/keepalived.conf.copy)
  * [u6 keepalived conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u6/keepalived.conf.copy)
* My Virtual IP is: `10.0.5.247`

* Start keepalived service: `sudo service keepalived start`