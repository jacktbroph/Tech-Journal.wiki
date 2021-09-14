This is my page for useful tips and techniques for Nmap. I will update this page as the semester goes on.
***
Here is the link to the official Nmap documentation page: https://nmap.org/book/man.html

### Nmap Port Scans:

* Scan against a specific port: `sudo nmap ip_address -p 443`
* Scan against a range of ports: `sudo nmap ip_address -p 1-6000`
* Scan against multiple specific ports: `sudo nmap ip_address -p 88,443,143,3389

### Nmap Flags:

* Service and Version Detection: `sudo nmap ip_address -sV`
* OS Detection: `sudo nmap ip_address -A`
* Script Scan: 
 
