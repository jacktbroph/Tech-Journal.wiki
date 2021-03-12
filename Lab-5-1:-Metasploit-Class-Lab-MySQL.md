# Metasploit Commands

### How to Initialize Metasploit Database
##### Type the following commands: 
* `student@kali:~$ sudo msfdb init`
* `student@kali:~$ sudo msfdb start`
* Enter the msfdb console by typing `msfconsole`

### How to Search Modules
* In the Metasploit console type the following command: `msf5 > info MODULE`

### How to Enter MySQL Module
* In Metasploit, type the command: `use auxiliary/scanner/mysql/mysql_login`

### How to Enter SSH Module
* In Metasploit, type the following command: `use auxiliary/scanner/ssh/ssh_login`

### How to Enter MySQL
* In Metasploit type the following command: `mysql -u root -p -h 192.168.119.129`
* Enter the root password when prompted