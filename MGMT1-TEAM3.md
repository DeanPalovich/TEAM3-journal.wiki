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