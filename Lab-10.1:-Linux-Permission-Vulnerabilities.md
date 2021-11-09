## Change Permissions on Linux:
* Change file owner to root: `sudo chown root FILENAME`
* Change group ownership of file to 'root' group: `sudo chgrp root FILENAME`

## SUID:
* Search for all root SUID programs: `find / -user root -perm -4000 -print 2> /dev/null`