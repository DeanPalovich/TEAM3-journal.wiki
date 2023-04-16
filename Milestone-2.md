
***
# TEAM 3 FINAL WIKI
## Documentation:
### **DHCP**
Configure basic IP addressing and gateway through nmtui
* IP: 172.16.1.10
* DNS Servers: 172.16.1.12,13
* Gateway: 172.16.1.2
* Hostname: DHCP1-TEAM3

Create two new admin accounts, one named deployer

Utilize yum to install the DHCP services

Configure the DHCP service

`nano /etc/dhcp/dhcpd.conf`

Add a few lines detailing the IP range and network information for the service

`subnet 172.16.1.0 netmask 255.255.255.0 {`

`      option routers 172.16.1.2;`

`      option subnet-mask 255.255.255.0;`

`      option domain-name "team3.local";`

`      option domain-name-servers 172.16.1.12, 172.16.1.13;`

`      range 172.16.1.100 172.16.1.150;`

Save the changes and quit the config file

Start the DHCP service using the default `systemctl` command and enable it to run on boot

Configure the firewall to intake incoming DHCP requests

`firewall-cmd --add-service=dhcp --permanent`

> Always add the --permanent to allow it to stay after restart

For redundancy move onto [DHCP2 configuration](https://github.com/DeanPalovich/TEAM3-journal/wiki/Milestone-2#dhcp-2), but now that DHCP is working, WKS1-2 can ran using DHCP

### WKS1-2
Navigate into the workstation

Head to the ethernet adapter options and click properties

Locate IPv4 and change the IPs and DNS to utilize DHCP to get appropriate addressing

Verify by checking `ipconfig /all` to see the DHCP server IP and new address
  
### DHCP 2
sudo nano installer00
set Ip 172.16.1.11 /24
set Ip gateway to 172.16.1.2
set dns servers to 172.16.1.12,172.16.1.13 


sudo yum install dhcp
vi /etc/dhcp/dhcpd.conf
router
dns servers 172.16.1.12,172.16.1.13
range
systemctl start dhcp 
## Network Diagram:

![TEAM3 Local Network](https://user-images.githubusercontent.com/89813772/232334594-d181adcb-e330-4a4c-803e-52661e69fbbf.png)
