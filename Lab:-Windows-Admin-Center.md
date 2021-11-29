## Installing Windows Admin Center on FS01:
Source: https://www.markou.me/2019/09/how-to-install-and-configure-windows-admin-center-on-windows-server-core-part1/

* Download the WAC Installer: 
  * `$dlPath = 'C:\Users\Administrator\Downloads\WAC.msi'`
  * `Invoke-WebRequest 'http://aka.ms/WACDownload' -OutFile $dlPath`

* Start Installer:
  * `$port = 443`
  * `msiexec /i $dlPath /qn /L*v log.txt SME_PORT=$port SSL_CERTIFICATE_OPTION=generate`

