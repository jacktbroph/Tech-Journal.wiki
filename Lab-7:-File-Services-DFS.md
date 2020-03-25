# Lab Description
In this lab we will be configuring 2 new VM's (dfs1 and dfs2). 


***

# Lab Notes

#### VM IP's

* dfs1: 10.0.5.16
* dfs2: 10.0.5.17

***

* SET DFS VMS TO LAN INTERFACE!!!!!
* Install the File Server Role on dfs1 and dfs2 via Server Manager
* Create a new share on dfs1 and dfs2: 'Computer Management > Shared Folders > Shares > Add New Share'
* Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01. 'MGMT > Add Roles and Features > Features > Remote Server Administration Tools > Role Administration Tools > File Service Tools > DFS Management Tools'
* Add the server roles DFS Namespace and DFS Replication for file and storage services on MGMT01. 'MGMT > Add Roles and Features > Server Roles > File and Storage Services > File and ISCSI Services > DFS Namespace and DFS Replication'
* Add the DFS Replication Role to DFS1 and DFS2



***

# Resources

***

# Terms of the Week
