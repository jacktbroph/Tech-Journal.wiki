### AWS USERNAME: `vocstartsoft/user1685794=jack.brophy@mymail.champlain.edu`


## Configure AWS Ubuntu 20.04 Server:
* On your AWS workbench, go to AWS Console
* Create Ubuntu 20.04 Server
  * Choose 't2 micro'
  * Security Group is `launch-wizard-1`
  * Create a keypair
    * Keypair is named `aws-sec440-jack`

* Launch the instance:
  * Set permissions for the .pem file: `chmod 400 /home/jack/aws-sec440-jack.pem`
  * Ssh to AWS ubuntu: `sudo ssh -i /home/jack/aws-sec440-jack.pem ubuntu@ec2-54-92-220-194.compute-1.amazonaws.com`

***

## Configure Wireguard VPN:

On both ubuntu peer and xubuntu-lan:
* Install Wireguard: `sudo apt install wireguard`

* Create Keypair:
  * Go to root
  * Go to wireguard directory: `cd /etc/wireguard`
  * Create keypair `umask 077; wg genkey | tee prKey | wg pubkey > puKey`

### Aws-ubuntu Interactive Configuration:
* `ip link add wg0 type wireguard`
* `ip addr add 10.0.101.1/24 dev wg0`
* `wg set wg0 private-key prKey`
* `wg set wg0 listen-port 51900`
* `ip link set wg0 up`

### xubuntu-lan Interactive Configuration:
* `ip link add wg0 type wireguard`
* `ip addr add 10.0.101.2/24 dev wg0`
* `wg set wg0 private-key prKey`
* `wg set wg0 listen-port 51900`
* `ip link set wg0 up`

### Set xubuntu-lan as a peer:
* Take the pub key on xubuntu-lan and paste it on aws-ubuntu:
  * `wg set wg0 peer XUBUNTU_PUBLIC_KEY allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`
* Do the same for xubuntu-lan to the peer:
  * `wg set wg0 peer AWS_PUBLIC_KEY allowed-ips 10.0.101.1/32 endpoint ec2-54-92-220-194.compute-1.amazonaws.com:51900`

### AWS Rules:
* One AWS under the 'Network and Security' Tab on the left, edit ubuntu security group
* Make sure the peer is set to TCP

### Configure wg0.conf on BOTH xubuntu-lan and AWS ubuntu:
* Edit the wg0.conf file: `sudo nano /etc/wireguard/wg0.conf`
* On both systems, add the IP address of that system
* On ONLY xubuntu-lan add the `PersistentKeepAlive` line and set the value to `25`
  * Links to both system's wg0.conf files will be provide at the end of the lab

***

## Configure AWS to web01-jack via LAN forwarding:

### Configuration

On AWS:
* Edit wg0.conf
  * Add `10.0.5.100` to the `AllowedIPs`

On xubuntu-lan:
* Edit wgo.conf:
  * Add PostUp and PostDown rules to the file

* Turn on forwarding for both systems
  * `sysctl -w net.ipv4.ip_forward=1`
  * `sysctl -p`

***

### Wireguard Configuration Files:

* Below are links to copies of my final wg0.conf files for both systems. (NOTE: I have removed any private/public keys from the copies for obvious reasons)
  * [aws-ubuntu wg0.conf](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/aws-ubuntu/wg0.conf)
  * [xubuntu-lan wg0.conf](https://github.com/jacktbroph/Tech-Journal/blob/master/SEC440/xubuntu-lan/wg0.conf)


***

## Lab Reflection:
This will include the page for my reflections for this lab

* [[Wireguard Lab Reflection]]