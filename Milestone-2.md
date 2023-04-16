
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
Utilize yum to install DHCP services
Configure the DHCP service
* nano /etc/dhcp/dhcpd.conf



sudo yum install dhcp
vi /etc/dhcp/dhcpd.conf
router
dns servers 172.16.1.12,172.16.1.13
range
systemctl start dhcp 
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
