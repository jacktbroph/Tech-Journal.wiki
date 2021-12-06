## Installing Windows Admin Center on FS01:
Source: https://adamtheautomator.com/download-windows-admin-center/

* Download the WAC Installer: 
  * `Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"`

* Start Installer:
  * `$msiArgs = @("/i", "$pwd\WAC.msi", "/qn", "/L*v", "log.txt", "SME_PORT=443", "SSL_CERTIFICATE_OPTION=generate")`
  * `Start-Process msiexec.exe -Wait -ArgumentList $msiArgs`

NOTE: If this does note work, try rebooting fs01!!!

***

## Add Extensions for AD and DNS on WAC:

* In WAC:
  * Go to Settings > Extensions
  * In Extensions, install the 'Active Directory' and 'Domain Name Service' extensions

