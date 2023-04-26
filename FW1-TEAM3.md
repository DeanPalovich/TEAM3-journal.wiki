# FW1 Configuration
## Milestone 1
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