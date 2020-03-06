# Lab Description


***

# Lab Notes
* Set the Controller, ansible1, and ansible2 VM's to the LAN Interface (/24)
* Controller IP: '10.0.5.90'
* Ansible1 IP: '10.0.5.91'
* Ansible2 IP: '10.0.5.92'

#### To Add A Named Sudo User in ubuntu:
* 'sudo -i'
* 'adduser jack'
* Add user to the sudo group: 'usermod -aG sudo jack'


#### To Set New Hostname in ubuntu:
* 'sudo hostnamectl set-hostname 'controller-jack' '
* Edit the file '/etc/hosts' and change 'ubuntu' to 'controller-jack'
* Check for the cloud-init package: 'ls -l /etc/cloud/cloud.cfg' (it should be installed by default)
* Open the cloud.cfg file: 'sudo nano /etc/cloud/cloud.cfg'
* Change the value of 'preserve_hostname' from 'false' to 'true'
* Confirm change with 'hostnamectl'

#### To Configure IP Address with Netplan on ubuntu:
* Change to the netplan directory: 'cd /etc/netplan'
* If not found create a new netplan config file named 01-netcfg.yaml
* Edit settings netcfg file
* Restart Networking: 'sudo netplan apply'
* If networking fails to function properly, use the command: 'sudo netplan --debug apply'

#### Create and Copy RSA keys on controller:
* Allow deployer permission to write to file: sudo chown deployer /home/deployer/.ssh
* Generate Keypair:'ssh-keygen'
* Copy Public Key to ansible VM's: 'sudo ssh-copy-id deployer@ansible1/2-jack'

#### Installing Ansible:
* 'sudo apt-add-repository ppa:ansible/ansible'
* 'sudo apt-get update'
* 'sudo apt-get install sshpass ansible -y'
* 'sudo apt-get install python-pip python-setuptools -y'
* 'sudo pip install wheel pywinrm pywinrm[kerberos]'

#### Prepare mgmt01 for ansible: 
* 'wget https://raw.githubusercontent.com/ansible/ansible/
develexamples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1'



***

# Resources
* https://www.techrepublic.com/article/how-to-configure-a-static-ip-address-in-ubuntu-server-18-04/
* https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1804
***


# Terms for the Week
* [[Ansible]]
* [[Webmin]]
* [[Chocolatey]]