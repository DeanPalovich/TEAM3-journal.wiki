# MGMT1 Configuration
## Milestone 1
Basic Config:

* Set Ip to: 172.16.1.14

* Subnet mask to 255.255.255.0

* Gateway to 172.16.1.2

* preferred DNS server: 172.16.1.12

* Alternate DNS 172.16.1.13

* Hostname: mgmt1-team3

* Join domain team3.local

Install some basic server roles and features to mgmt1

* ADDS and ADLDS Tools
	
* DHCP Tools
	
* DNS Tools
	
* FS Tools

Connect dc1 to mgmt server list 
	
> Make sure to also right click it and “Manage as…” a domain admin

Add a named domain admin account and a named domain account through Users and Computers list

Add -adm to the Domain Admins group

Create a reverse lookup zone within DNS manager for the 172.16.1 network

### **AFTER CONFIGURING DC2**

Connect dc2 to mgmt server list.

“Manage as…”

Change dc2 features and roles for domain server privilege (copy the same features and/or roles as the initial DC)

After features are installed elevate DC2 to a Domain Controller

Input necessary domain information

Once completed DC2 is now a second domain controller for team3.local


## Milestone 2

Update all DNS records as systems are added and IPs are configured


## Final Milestone
### Create DFS Namespace
Log-on to MGMT1

Install the following tools to MGMT1
* DFS Management Tools
* DFS Namespace
* DFS Replication

**Install DFS Replication to the two DFS servers as well**

Go into DFS Management

Create a new Namespace

Configure the namespace to be a domain-based namespace

Make the path to C:\DFSRoots\*name*

Create a folder to store replicated data from DFS1 and DFS2

Add DFS1/2 as folder targets to the new folder

Create a replication group to sync them

Add the DFS servers to the replication group

After creation the shares should be able to be accessed by domain WKS'

### Creating GPO's

Navigate to the Users and Computers through MGMT1

Add a new OU(s) to tie one of the GPO's to

Arrange the users and computers into the OUs in the manner they'll be affected by them

**EX:**

![Capture26](https://user-images.githubusercontent.com/89813772/235003364-ac739b38-8c99-4e1b-8e82-fae4543b767f.PNG)

Once arranged, go into GPO Manager via the tools in MGMT1

Create and tie the GPO's to their necessary OUs

**Policies I enforced:**
* Wallpaper GPO:
  1. Desktop Wallpaper
* DFSShare GPO:
  1. Set user home folder
  1. Set roaming profile path for all users logging into this computer
* Remote Access GPO:
  1. Allow users to connect remotely by using Remote Desktop Services

Once all the GPO's are tied to their respective OU's, as well as the users and computers needed are present in said OU's, the GPO's should successfully be enforced







