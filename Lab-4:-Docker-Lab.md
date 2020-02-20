# Lab Description
In this lab we are going to be configuring our new ubuntu server named Docker01. We are then going to install and configure the Docker service.

***

# Lab Notes
* Set Docker01 VM Network to: LAN-jack.brophy
* Docker01 IP Address: 10.0.5.12
* Default Ubuntu Login: champuser/Ch@mpl@1n!20

***

#### To Configure IP Address with Netplan:
* Change to the netplan directory: 'cd /etc/netplan'
* If not found create a new netplan config file named 01-netcfg.yaml
* Edit settings netcfg file
* Restart Networking: 'sudo netplan apply'
* If networking fails to function properly, use the command: 'sudo netplan --debug apply'

***

#### To Add A Named Sudo User:
* 'sudo -i'
* 'adduser jack'
* Add user to the sudo group: 'usermod -aG sudo jack'

***


#### To Set New Hostname:
* 'sudo hostnamectl set-hostname docker01-jack'
* Edit the file '/etc/hosts' and change 'ubuntu' to 'docker01-jack'
* Check for the cloud-init package: 'ls -l /etc/cloud/cloud.cfg' (it should be installed by default)
* Open the cloud.cfg file: 'sudo nano /etc/cloud/cloud.cfg'
* Change the value of 'preserve_hostname' from 'false' to 'true'
* Confirm change with 'hostnamectl'

***

#### To Disable Remote Root SSH:
* Open the '/etc/ssh/sshd_config' file
* Change the value of 'PermitRootLogin' from 'yes' to 'no'
* Restart the SSH service: 'sudo service ssh restart'

***

#### Installing Docker:
* Update Existing Packages with: 'sudo apt update'
* 'sudo apt install apt-transport-https ca-certificates curl software-properties-common'
* 'curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -'
* 'sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"'
* 'sudo apt update'
* Confirm that you are installing from the Docker repo: 'apt-cache policy docker-ce'
* Install Docker: 'sudo apt install docker-ce'
* Check if Docker is running: 'sudo systemctl status docker'
* Add Named User to 'docker' Group: 'sudo usermod -aG docker jack'
* Confirm User Has Been Added to Group: 'id -nG'

##### Docker Commands:
* View all subcommands: 'docker'
* View Options for a Specific Command: 'docker {docker-subcommand} --help'
* View System-wide Docker Info: 'docker info'

#### Installing Docker-Compose Package:
* Install Docker-Compose Package: 'sudo curl -L https://github.com/docker/compose/releases/download/1.25.4/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose'
* Set Permissions: 'sudo chmod +x /usr/local/bin/docker-compose'
* Verify Installation: 'docker-compose --version'

***

#### Create and Configure Wordpress Image:
* Create an Empty Project Directory: 'mkdir WPDir'
* Inside the directory create a file named 'docker-compose.yml'
* In the file, insert wordpress blog and MySQL instance
* Run: 'docker-compose up -d'
* Access the Wordpress from a browser using the hostname: 'http://docker01-jack:8000/'

***
# References
* https://www.techrepublic.com/article/how-to-configure-a-static-ip-address-in-ubuntu-server-18-04/
* https://linuxize.com/post/how-to-create-a-sudo-user-on-Ubuntu/
* https://linuxize.com/post/how-to-change-hostname-on-ubuntu-18-04/
* https://www.a2hosting.com/kb/getting-started-guide/accessing-your-account/disabling-ssh-logins-for-root
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
* https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04
* https://docs.docker.com/engine/reference/commandline/run/
* https://docs.docker.com/compose/wordpress/

***

# Topics/Terms for the Week
* [[Wordpress]]
* [[Docker-Composer]]
* [[Netplan]]