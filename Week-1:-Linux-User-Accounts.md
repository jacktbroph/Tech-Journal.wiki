These are my notes for Week 1
***

### Make home directory private:
* `chmod 700 /home/testuser/`
* Check with `ls -ld /home/testuser`

### Set Password reset values:
* Edit desired values in the file `/etc/login.defs`
* Reboot

### Define Shell and Skel directory:
* Edit the file `/etc/default/useradd`
* For the `SHELL` line:
  * Change `SH` to `BASH`
* Uncomment the `SKEL` line
* For the `INACTIVE` line:
  * Uncomment
  * Change the value to `0`

### Set testuser's password inactive:
* `chage --inactive 0 testuser`
* Check with `chage -l testuser`

