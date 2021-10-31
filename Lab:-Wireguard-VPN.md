## Configure AWS Ubuntu 20.04 Server:
* On your AWS workbench, go to AWS Console
* Create Ubuntu 20.04 Server
  * Choose t2 micro
  * Security Group is `launch-wizard-1`
  * Create a keypair
    * Keypair is named `aws-sec440-jack`

* Launch the instance:
  * chmod 400 /home/jack/aws-sec440-jack.pem
  * sudo ssh -i /home/jack/aws-sec440-jack.pem ubuntu@ec2-54-92-220-194.compute-1.amazonaws.com

***

## Configure Wireguard VPN:

On both ubuntu peer and xubuntu-lan:
* Install Wireguard: `sudo apt install wireguard`

* Create Keypair:
  * Go to root
  * Go to wireguard directory: `cd /etc/wireguard`
  * Create keypair `umask 077; wg genkey | tee privatekey | wg pubkey > publickey`
