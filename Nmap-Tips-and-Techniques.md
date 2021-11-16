This is my page for useful tips and techniques for Nmap. I will update this page as the semester goes on.
***
Here is a link to the official Nmap documentation page: https://nmap.org/book/man.html

### Nmap Port Scans:

* Scan Against a Specific Port: `sudo nmap ip_address -p 443`
* Scan Against a Range of Ports: `sudo nmap ip_address -p 1-6000`
* Scan Against Multiple Specific Ports: `sudo nmap ip_address -p 88,443,143,3389`
* Fast Scan: `sudo nmap -sS -vvv IP_ADDRESS`

### Nmap Flags:

* Service and Version Detection: `sudo nmap ip_address -sV`
* OS Detection: `sudo nmap ip_address -O`
* Script Scan: `sudo nmap ip_address -sC`
* All the Above Flags: `sudo nmap ip_address -A`
 
