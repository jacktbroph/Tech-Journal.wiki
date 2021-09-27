This is my page for the port forwarding configuration> This configuration applies
***

DO THIS FOR BOTH VYOS1 AND VYOS2!!!!!

## HTTP Port Forwarding NAT Rule:
* `set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"`
* `set nat destination rule 10 destination port 80`
* `set nat destination rule 10 inbound-interface eth0`
* `set nat destination rule 10 protocol tcp`
* `set nat destination rule 10 translation address 10.0.5.100`

## SSH Port Forwarding NAT Rule:
* `set nat destination rule 10 description "Port Forwarding SSH from WAN to Web01"`
* `set nat destination rule 10 destination port 22`
* `set nat destination rule 10 inbound-interface eth0`
* `set nat destination rule 10 protocol tcp`
* `set nat destination rule 10 translation address 10.0.5.100`