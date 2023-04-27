# DFS1 Configuration
## Milestone 1
N/A
## Milestone 2
N/A
## Final Milestone
Log-in to DFS1

Perform basic IP and name config with `sconfig` **(Config DFS2 as well after)**
* IP: 172.16.1.20
* Subnet: 255.255.255.0
* Gateway: 172.16.1.2
* DNS: 172.16.1.12,13
* Hostname: DFS1-TEAM3

After config go into MGMT1

Install the File Server role to DFS1 and DFS2

Enter Computer Management via DFS1 on the Server Manager

Go into shares and create a new share for DFS1
> Make sure to give everyone read access

Do the same for DFS2

You should now be able to access both DFS server shares on the workstations

Head over to MGMT1 to [configure the namespace](https://github.com/DeanPalovich/TEAM3-journal/wiki/MGMT1-TEAM3#create-dfs-namespace) to pull both shares onto one folder within the domain

# DFS2 Configuration
## Milestone 1
N/A
## Milestone 2
N/A
## Final Milestone
Same basic config with IP's changed where necessary, **further config is done alongside DFS1**
* IP: 172.16.1.21
* Subnet: 255.255.255.0
* Gateway: 172.16.1.2
* DNS: 172.16.1.12,13
* Hostname: DFS2-TEAM3