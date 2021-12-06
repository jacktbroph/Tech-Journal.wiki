## Installing Windows Admin Center on FS01:
Source: https://adamtheautomator.com/download-windows-admin-center/

* Download the WAC Installer: 
  * `Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"`

* Start Installer:
  * `$msiArgs = @("/i", "$pwd\WAC.msi", "/qn", "/L*v", "log.txt", "SME_PORT=443", "SSL_CERTIFICATE_OPTION=generate")`
  * `Start-Process msiexec.exe -Wait -ArgumentList $msiArgs`

* Connect to WAC via browser:
  * `https://10.0.5.7:443/`

NOTE: If this does note work, try rebooting fs01!!!

***

## Add Extensions for AD and DNS on WAC:
Source: https://4sysops.com/archives/managing-active-directory-dns-and-dhcp-with-windows-admin-center/

* In WAC:
  * Go to Settings > Extensions
  * In Extensions, install the `Active Directory` and `DNS` extensions

***

## Fix Connection Error for wks01:
Source: https://stackoverflow.com/questions/42384177/allowing-winrm-in-the-windows-firewall

* On wks01:
  * `Enable-PSRemoting -Force`