# WKS1 Configuration
## Milestone 1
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

### **AFTER FINISHING DC1 AND DC2 ALONG WITH MGMT1

Once domain is set up 

Connect through control panel and select domain and hostname

Change hostname and enter domain name

Change preferred DNS server: 172.16.1.12

Alternate DNS 172.16.1.13


## Milestone 2
### DHCP Configuration
Navigate into the workstation

Head to the ethernet adapter options and click properties

Locate IPv4 and change the IPs and DNS to utilize DHCP to get appropriate addressing

Verify by checking `ipconfig /all` to see the DHCP server IP and new address


# WKS2 Configuration
## Milestone 1

Once domain is established

Go into ethernet settings and change ipv4 network address to 172.16.1.101

Subnet mask to 255.255.255.0

Gateway to 172.16.1.2

preferred DNS server: 172.16.1.12

Connect to control panel and select System settings

Change hostname and enter domain name

Add Alternate DNS 172.16.1.13

IF PROBLEMS WITH INTERCONNECTIVITY PERSIST, DISABLE WINDOWS FIREWALL FOR WINDOWS MACHINES


## Milestone 2
### DHCP Configuration
Navigate into the workstation

Head to the ethernet adapter options and click properties

Locate IPv4 and change the IPs and DNS to utilize DHCP to get appropriate addressing

Verify by checking `ipconfig /all` to see the DHCP server IP and new address