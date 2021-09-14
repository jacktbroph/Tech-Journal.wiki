# Notes

### Allow Remote Desktop Access on Win 10 via CMD:
* Open command prompt as administrator
* Type the following command:
  * `reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f`

* Source: https://www.thewindowsclub.com/enable-remote-desktop-using-command-line


### Enable High Performance Mode on Win 10:
* Open Powershell as Admin
* Check Power scheme with `powercfg -list`
* Find the GUID for "High Performance" and enter the following command:
  * `powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c`

### NMAP Techniques:

##### NMAP Scan Against a Specific Port:
* `sudo nmap ip_address -p 443`

##### NMAP Scan Against a Range of Ports:
* `sudo nmap ip_address -p 1-6000`
