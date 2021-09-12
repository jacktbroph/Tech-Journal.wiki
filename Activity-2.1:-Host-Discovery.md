## Reflection for Module 2:
(DATE: 9/12/21) This module taught me a lot about different types of scans. I am interested to see how we utilize different NMAP scans in the future. I also learned a fair amount about making bash scripts from my groupmates during this assignment which I'm sure will come in handy further down the road.


***

## NOTES:

***NOTE***
This was a group assignment. I did my own submissions for the assignment but I do NOT take full credit for the code below, as my group did it together. Other credit goes to Aaron Degrave and Nicholas Martel who were my groupmates for this assignment.

### Source Code for Ping:
```
#/bin/bash

for i in `seq 2 50`
do
ping -c1 10.0.5.$i | grep "64 bytes"
done
```

### Source Code for fping:
```
#/bin/bash

for i in `seq 2 50`
do
fping -c1 10.0.5.$i | grep "64 bytes"
done
```

### Source Code for NMAP:
```
#/bin/bash

for i in `seq 2 50`
do
namp -sn 10.0.5.$i -oG - | awk '$4=="Status:" && $5=="Up" {print $2, $3}'
done
```
