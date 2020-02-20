# Lab Description
* In this lab we will be working more in depth with Git. We will be adding configurations, source files, and scripts to our repository.

***

# Lab Notes
* Install Git on docker01 if not already installed: 'sudo apt install git'
* Pull your GitHub repo down to docker01: 'git clone https://github.com/jacktbroph/Tech-Journal'
* Create a directory within your local repo to capture configuration info
* Add configuration files to your new directory: 'sudo mv cloud.cfg 50-cloud-init.yaml 
docker-compose.yml docker.txt hosts Tech-Journal
* Create README.md file with: 'echo "docker01 configuration" >> README.md'
* Add with: 'git add .'
* Configure email: 'git config user.email jack.brophy@mymail.champlain.edu'
* Configure username: 'git config user.name jacktbroph'
* Commit the changes: 'git commit -m "added a README file"'
* Push the repo to GitHub: 'git push'

***

# Sources
*