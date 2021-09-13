# Notes

### Allow Remote Desktop Access on Win 10 via CMD:
* Open command prompt as administrator
* Type the following command:
  * `reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f`

Source: https://www.thewindowsclub.com/enable-remote-desktop-using-command-line



