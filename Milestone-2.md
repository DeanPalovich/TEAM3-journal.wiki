
***
# TEAM 3 FINAL WIKI
## Documentation:
### **DHCP**
Configure basic IP addressing and gateway through nmtui
* IP: 172.16.1.10/11
* DNS Servers: 172.16.1.12,13
* Gateway: 172.16.1.2
* Hostname: DHCP1-TEAM3

Create two new admin accounts, one named deployer
> This is for later use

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

For redundancy configure DHCP2 in the same manner, but now that DHCP is working, [WKS1-2](https://github.com/DeanPalovich/TEAM3-journal/wiki/Milestone-2#wks1-2) can run using DHCP

### MGMT2

Configuration in Ubuntu is a little different then other OS's

Start by navigating to the file housing the netplan yaml file

`nano /etc/netplan/"filename.yaml"`

Add the corresponding network information below your network interface

`      dhcp4: no`

`      addresses: [172.16.1.151/24]`

`      gateway4: 172.16.1.2`

`      nameservers:`

`        addresses: [172.16.1.12, 172.16.1.13]`

### WKS1-2
Navigate into the workstation

Head to the ethernet adapter options and click properties

Locate IPv4 and change the IPs and DNS to utilize DHCP to get appropriate addressing

Verify by checking `ipconfig /all` to see the DHCP server IP and new address
   
## Network Diagram:

![TEAM3 Local Network](https://user-images.githubusercontent.com/89813772/232334594-d181adcb-e330-4a4c-803e-52661e69fbbf.png)
