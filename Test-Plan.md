This is where our test plan documentation will go

***

Req Number/Group Member | Test Method | Expected Outcome | Actual Outcome | Success or Failure?
----------------------- | ----------- | ---------------- | -------------- | -------------------
Routing (Kabien Gardner) | To test this, I will ping all non-redundant machines, the internet, and both MGMT1&2, as they are on different operating systems, from FW, MGMT1, and W1 | Successful pings to each non-redundant Linux-based system and the internet from the designated systems. Windows systems are not expected to be pingable | The internet, all non-Windows systems, and DC1 were pingable by FW, MGMT1, and W1 systems. MGMT1, DFS, and W servers were not pingable by any system. | Success
1 (Jack Brophy) | To test this requirement, I will power down DC1 and attempt to login to W1, W2, and MGMT1 with a domain account | If the test functions as expected, then the domain user will be able to login even if DC1 is down | The domain user was in fact able to login on each system even though DC1 was powered down | Success
2 (Kabien Gardner) | To test the redundancy of the DHCP servers, I will first check to see each if W1 has an IP address, and then I will release and renew the IP to make sure DHCP works. Then I will turn off DHCP1 and repeat the test | If all goes well, W1 will have an IP, DHCP will lease it a new one, and it will be able to do so while DHCP1 is powered down | DHCP services were still available while DHCP1 was off | Success
3 (Jack Brophy) | MGMT2 will use Ansible to run interactive commands against several managed Linux machines | Ansible should be able to run commands against the systems without trouble | Commands were able to be run on the systems managed by Ansible | Success
4 (Jack Brophy) | Ansible will be used to deploy an application to the managed systems | The chosen application should show up on the systems managed by MGMT2 | An application was not able to be deployed to UTIL via Ansible | Failure
5 (Kabien Gardner) | For this requirement, I will run commands to identify the current domain of the MGMT1, DC1/2, DFS1/2, DHCP1/2 and W1/2 computers | Results of the commands will show that all Windows machines and DHCP machines are joined to the domain | When queried, every Windows system reported out as being joined to the domain | Success
6 () | The created admins group account will be used to log into multiple Linux systems on the domain | If the AD group was created properly, the account will be able to login to any Linux machine |
7 () | A wiki | The wiki should be able to be accessed from
8 () | A remote desktop session will be established from W1 to W2 | The RDP session should connect and be usable |
9 () | The managed systems will be checked for the new wallpaper applied via Group Policy | MGMT1 and W1/2 should have a new wallpaper when the Group Policy is applied |
11 () | Ansible will install a new apt package to managed systems | DOCKER files will show the apt package that was installed via Ansible |
12 () | Ansible will install a new yum package to managed systems | DHCP/UTIL files will show the yum package that was installed via Ansible | We were not able to install a new yum package using ansible | Failure
13 () | The created local Linux user account will login to a system on the network | The user created with Ansible should be able to login to any Linux system | We were not able to create a local Linux user | Failure
14 () | The created Windows Domain user account will login to a system on the network | The user created with Ansible should be able to login to any Windows system | We were not able to create a local Windows Domain User | Failure