This is my configuration page for web02.

DONT FORGET TO MAKE SURE THAT THE NETWORK INTERFACE IN SET TO LAN!!!!
***
# Create New Elevated User:
* Create User: `useradd jack`
* Set Password: `passwd jack`
* Elevate User: `usermod -aG wheel jack`
***
# Configure Routing:
* Go to nmtui: `sudo nmtui`
* Edit a connection > choose network
* Under IPv4 Configuration:
  * Set to "Manual"
  * Add IP Address
  * Add Gateway
  * Add DNS Server
  * Click "OK"
***
# Set Hostname: 
* Enter nmtui: `sudo nmtui`
* Set System Hostname to "web02-jack"
* reboot
***
# Disallow Remote Root Login:
* Edit the SSH Config File: `/etc/ssh/sshd_config`
* Uncomment the line `PermitRootLogin` and set its value to `no`
***
# Allow SSH and HTTP Ports Through the Web01 Firewall:
* Allow TCP: `sudo firewall-cmd --add-port=80/tcp --permanent`
* Allow SSH: `sudo firewall-cmd --add-port=22/tcp --permanent`
* Reload the firewall: `sudo firewall-cmd --reload`
***

# Create Custom Apache Welcome Page:
* Delete default welcome page: `sudo rm /etc/httpd/conf.d/welcome.conf`
* Create a new html file: `sudo nano /var/www/html/index.html`
* In this file, add the following lines from the below link:
  * My index.html file: 

***
# MFA Setup:

### Install Google Authenticator:
* Install EPEL Package: `sudo yum install -y epel-release`
* Install Google Authenticator: `sudo yum install -y google-authenticator qrencode qrencode-libs`

### Run Google Authenticator:
* Run it to save the private key in a specified directory: `google-authenticator -s ~/.ssh/google_authenticator`
* A QR code will appear. Scan it with the Google Authenticator app.
* Save the emergency scratch code somewhere save!

### Configure SSH to Use Google Authenticator:
* Edit the SSH Config file: `/etc/ssh/sshd_config`
* Uncomment and set values of the lines `ChallengeResponseAuthentication` and `UsePAM` to `yes`
* Edit the PAM Rule file: `/etc/pam.d/sshd`
  * Add the following line: `auth     required     pam_google_authenticator.so secret=${HOME}/.ssh/google_authenticator`
* Restart the SSH service: `sudo systemctl restart sshd`

My ssh_config File: [ssh_config](https://github.com/jacktbroph/Tech-Journal/blob/7947149f1b6e1b236756b3419cb040d56d4e96ea/SEC440/web01/sshd_config)

My pam.d/sshd File: [sshd](https://github.com/jacktbroph/Tech-Journal/blob/7947149f1b6e1b236756b3419cb040d56d4e96ea/SEC440/web01/sshd)

#### Source: https://www.linuxbabe.com/redhat/ssh-two-factor-authentication-centos-rhel
***