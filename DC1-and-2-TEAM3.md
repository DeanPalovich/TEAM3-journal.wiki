# DC1 Configuration
## Milestone 1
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

# DC2 Configuration
## Milestone 1
**THIS WAS DONE AFTER MGMT SETUP**

Perform the same basic config like the last DC
	
* IP: 172.16.1.13
	
* Netmask: 255.255.255.0
	
* Gateway: 172.16.1.2
	
* DNS: 172.16.1.12
	
* Hostname: dc2-team3

After basic configuration, add the DC2 to your domain through sconfig