## Installing Windows Admin Center on FS01:
Source: https://www.markou.me/2019/09/how-to-install-and-configure-windows-admin-center-on-windows-server-core-part1/

#### Create temporary directory for WAC files:
* `New-Item -Path C:\Downloads -ItemType directory`

#### Download WAC binaries:
* `wget "http://aka.ms/WACDownload" -outfile "C:\Downloads\WindowsAdminCenterCurrent.msi"`
