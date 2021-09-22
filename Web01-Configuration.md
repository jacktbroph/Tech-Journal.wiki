This is my configuration page for web01.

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
* Enter nmtui: `nmtui`
* Set System Hostname to "web01-jack"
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
# MFA Setup:

### Install Google Authenticator:
* Install EPEL Package: `sudo yum install -y epel-release`
* Install Google Authenticator: `sudo yum install -y google-authenticator qrencode qrencode-libs`

### Run Google Authenticator:
* Run it to save the private key in a specified directory: `google-authenticator -s ~/.ssh/google_authenticator`
* A QR code will appear. Scan it with the Google Authenticator app.
* Save the emergency scratch code somewhere save!

### Configure SSH to Use Google Authenticator:
* Edit the SSH Config File: `/etc/ssh/sshd_config`
* Uncomment and set the values of the lines `ChallengeResponseAuthentication` and `UsePAM` to `yes`
* Edit the PAM Rule File: `/etc/pam.d/ssh`
* Add the following Line:
  * `auth     required     pam_google_authenticator.so secret=${HOME}/.ssh/google_authenticator`
* Restart the SSH Service: `sudo systemctl restart sshd`

#### Source: https://www.linuxbabe.com/redhat/ssh-two-factor-authentication-centos-rhel
***