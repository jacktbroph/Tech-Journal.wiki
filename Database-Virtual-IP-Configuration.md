# Configure Virtual Floating IP Address using keepalived
Reference: https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/

### Configure keepalived:
On u4-6: 
* Install keepalived: `sudo apt-get install keepalived`
* Create a configuration file: `sudo nano /etc/keepalived/keepalived.conf`
* Below are links to my config files, set them accordingly:
  * [u1 keepalived conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u1/keepalived.conf)
  * [u2 keepalived conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u2/keepalived.conf)
  * [u3 keepalived conf file](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/u3/keepalived.conf)
* My Virtual IP is: `10.0.5.247`

* Start keepalived: `sudo service keepalived start`