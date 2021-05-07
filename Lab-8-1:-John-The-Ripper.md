# Notes

## Using John the Ripper

* MAKE SURE TO SUDO! Unelevated users cannot use the john command.

#### Get copy of password file with Unshadow
* `sudo unshadow /etc/passwd /etc/shadow > mypasswd`

#### Crack Password File
* `sudo john mypasswd`

#### Show Cracked Passwords
* `sudo john --show mypasswd`