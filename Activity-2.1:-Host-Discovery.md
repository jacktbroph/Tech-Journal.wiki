# NOTES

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
