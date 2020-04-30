This is where our test plan documentation will go

***

Req Number/Group Member | Test Method | Expected Outcome | Actual Outcome | Success or Failure?
----------------------- | ----------- | ---------------- | -------------- | -------------------
1 (Jack Brophy) | To test this requirement, I will power down DC1 and attempt to login to W1, W2, and MGMT1 with a domain account | If the test functions as expected, then the domain user will be able to login even if DC1 is down | The domain user was in fact able to login on each system even though DC1 was powered down | The test was a success
Routing (Kabien Gardner) | To test this, I will ping all non-redundant machines, the internet, and both MGMT1&2, as they are on different operating systems, from FW, MGMT1, and W1 | Successful pings to each non-redundant Linux-based system and the internet from the designated systems. Windows systems are not expected to be pingable | The internet, all non-Windows systems, and DC1 were pingable by FW, MGMT1, and W1 systems. MGMT1, DFS, and W servers were not pingable by any system. | This test was a success
2 (Kabien Gardner) | To test the redundancy of the DHCP servers, I will first check to see each if W1 has an IP address, and then I will release and renew the IP to make sure DHCP works. Then I will turn off DHCP1 and repeat the test | If all goes well, W1 will have an IP, DHCP will lease it a new one, and it will be able to do so while DHCP1 is powered down | DHCP services were still available while DHCP1 was off | The test was a success
3 () | MGMT2 will use Ansible to run interactive commands against several managed Linux machines | Ansible should be able to run commands against the systems without trouble |
4 () | Ansible will be used to deploy an application to the managed systems | The chosen application should show up on the systems managed by MGMT2 |
5 (Kabien Gardner) | For this requirement, I will run commands to identify the current domain of the MGMT1, DC1/2, DFS1/2, DHCP1/2 and W1/2 computers | Results of the commands will show that all Windows machines and DHCP machines are joined to the domain | When queried, every Windows system reported out as being joined to the domain | This test was a success
