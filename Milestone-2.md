
***
# TEAM 3 FINAL WIKI
## Documentation:
### DHCP
sudo nano installer00
set Ip 172.16.1.10 /24
set Ip gateway to 172.16.1.2
set dns servers to 172.16.1.12,172.16.1.13 
set hostname to dhcp1-team3


sudo yum install dhcp
vi /etc/dhcp/dhcpd.conf
router
dns servers 172.16.1.12,172.16.1.13
range

### DHCP 2

## Network Diagram:

