* MAKE SURE INTERFACES FOR VM ARE SET CORRECTLY ON VMWARE !!!!!

***

## Create Elevated Named User “bob”

* `sudo i` → elevate to root
* `adduser bob` → add new user bob
* `usermod -aG sudo bob` → elevate bob to sudo

***

## Configure Networking Using netplan

* `sudo nano /etc/netplan/01-netcfg.yamls` → Create new netconfig.yaml file
![image](https://user-images.githubusercontent.com/60489734/80520382-589bff80-8957-11ea-9663-c0e5382a184c.png)

* 