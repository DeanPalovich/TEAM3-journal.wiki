# **TEAM 3 FINAL WIKI**

## Documentation:

### **FW:**

Select interface 2 

Wan IP address: 10.0.17.111/24

Wan upstream gateway: 10.0.17.2

Lan IP address: 172.16.1.2/24

### **W1:** 

Go into Ethernet settings and change ipv4 network address to 172.16.1.100

Subnet mask to 255.255.255.0

Gateway to 172.16.1.2

Preferred dns to 172.16.1.2

Rename system to wks1-team3

Navigate to FW IP address through a browser and follow the PFSense setup wizard
		
* User: admin
		
* Pass: pfsense

* * Change hostname to fw1-team3

* * Domain to team3.local

* * DNS to 8.8.8.8

* * Uncheck block RFC1918 Private Networks 

### **DC1:**

Perform basic configurations to start, type sconfig

Change settings to match:
	
* IP: 172.16.1.12
	
* Netmask: 255.255.255.0
	
* Gateway: 172.16.1.2
	
* Preferred DNS: 172.16.1.2
	
* Computer Name: dc1-team3

Utilizing powershell, install AD services with management tools
*  “Install-WindowsFeature AD-Domain-Services -IncludeManagementTools”

Create the new domain forest using the initial DC and elevate it to a DC
*  “Install-ADDSForest -DomainName team3.local”

After reboot the server should be good to go as the initial DC

### **Mgmt1:**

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


### **DC2:**

**THIS WAS DONE AFTER MGMT SETUP**

Perform the same basic config like the last DC
	
* IP: 172.16.1.13
	
* Netmask: 255.255.255.0
	
* Gateway: 172.16.1.2
	
* DNS: 172.16.1.12
	
* Hostname: dc2-team3

After basic configuration, add the DC2 to your domain through sconfig


### **Mgmt1:**

Connect dc2 to mgmt server list.

“Manage as…”

Change dc2 features and roles for domain server privilege (copy the same features and/or roles as the initial DC)

After features are installed elevate DC2 to a Domain Controller

Input necessary domain information

Once completed DC2 is now a second domain controller for team3.local


### **W1:**

Once domain is set up 

Connect through control panel and select domain and hostname

Change hostname and enter domain name

Change preferred DNS server: 172.16.1.12

Alternate DNS 172.16.1.13


### **W2:**

Once domain is established

Go into ethernet settings and change ipv4 network address to 172.16.1.101

Subnet mask to 255.255.255.0

Gateway to 172.16.1.2

preferred DNS server: 172.16.1.12

Connect to control panel and select System settings

Change hostname and enter domain name

Add Alternate DNS 172.16.1.13

**IF PROBLEMS WITH INTERCONNECTIVITY PERSIST, DISABLE WINDOWS FIREWALL FOR WINDOWS MACHINES**

## Group Network Diagram:

![TEAM3 Local Network (2)](https://user-images.githubusercontent.com/89813772/229379801-01510329-c365-455e-8bed-a93c0fac9b31.png)

