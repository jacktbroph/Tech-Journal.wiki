# NOTES:

## Cewl Usage:
* Create a wordlist: `cewl -w devinList.txt -d 0 -url http://10.0.5.21/bios/devin/`

## Rsmangler Usage:
* `cat devinKeywords.txt | rsmangler -y -T -m 9 -x 12 -d -f -> devin_pass.txt`

## Medusa Usage:
* `medusa -h 10.0.5.20 -u dpaden -P devin_pass.txt -M http`

## Issues:
