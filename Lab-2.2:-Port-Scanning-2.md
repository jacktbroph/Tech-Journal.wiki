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

### Nmap Techniques:
Below is a link to my wiki page on Nmap tips and techniques:
* https://github.com/jacktbroph/Tech-Journal/wiki/Nmap-Tips-and-Techniques