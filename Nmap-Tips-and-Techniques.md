This is my page for useful tips and techniques for nmap. I will update this page as the semester goes on.
***
Here is the link to the official NMAP documentation page. Because why not?
Link: https://nmap.org/book/man.html

### NMAP Port Scans:

* Scan against a specific port: `sudo nmap ip_address -p 443`
* Scan against a range of ports: `sudo nmap ip_address -p 1-6000`
* Scan against multiple specific ports: `sudo nmap ip_address -p 88,443,143,3389

### NMAP Flags:

* Service and Version Detection: `sudo nmap ip_address -sV`
* OS Detection: `sudo nmap ip_address -A`
* Script Scan: 
 
