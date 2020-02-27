# Lab Description
* In this lab we will be working more in depth with Git. We will be adding configurations, source files, and scripts to our repository. We will pull our Teach-Journal repo to docker01, mgmt01 and web01.

***

# Lab Notes
* Install Git on docker01 if not already installed: 'sudo apt install git'
* Pull your GitHub repo down to docker01: 'git clone https://github.com/jacktbroph/Tech-Journal'
* Create a directory within your local repo to capture configuration info
* Copy configuration files and move them to your new directory
docker-compose.yml docker.txt hosts Tech-Journal
* Create README.md file with: 'echo "docker01 configuration" >> README.md'
* Add with: 'git add .'
* Configure email: 'git config user.email jack.brophy@mymail.champlain.edu'
* Configure username: 'git config user.name jacktbroph'
* Commit the changes with a message: 'git commit -m "added a README file"'
* Push the repo to GitHub: 'git push'
* Add your hostname to a README file: 'echo $HOSTNAME >> README.md'
* Install Git on web01: 'sudo yum install git'
* Clone your Tech-Journal repo to web01: 'git clone https://github.com/jacktbroph/Tech-Journal'
### Create Script to Harden SSH

***

# Sources
* https://www.cyberciti.biz/faq/copy-command/
* https://www.systutorials.com/how-to-get-the-hostname-of-the-node-in-bash/
* https://plone.lucidsolutions.co.nz/linux/io/simple-bash-script-to-create-a-user-with-ssh-key