## Add DNS Servers to Web01 Network Configuration
* Go to network configuration: `sudo nmtui`
* Under "DNS Servers", add the following addresses:
  * `10.0.5.1`
  * `10.0.5.2`
  * `10.0.5.3`
* Restart network: `sudo systemctl restart network`