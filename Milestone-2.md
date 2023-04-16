
***
# Documentation:
## **MGMT1**
### Updates
Update all DNS records as systems are added and IPs are configured

## **DHCP**
### Config
Configure basic IP addressing, gateway, etc. through nmtui
* IP: 172.16.1.10-11/24
* DNS Servers: 172.16.1.12,13
* Gateway: 172.16.1.2
* Hostname: DHCP1-TEAM3
* Search Domain: team3.local

Create two new admin accounts, one named deployer
> This is for later use

### DHCP Install and Setup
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

## **MGMT2**
### Basic Config
Start by adding two new admin users, one named deployer

Configuration in Ubuntu is a little different then other OS's

Start by navigating to the file housing the netplan yaml file

`nano /etc/netplan/"filename.yaml"`

Add the corresponding network information below your network interface

`      dhcp4: no`

`      addresses: [172.16.1.151/24]`

`      gateway4: 172.16.1.2`

`      nameservers:`

`        addresses: [172.16.1.12, 172.16.1.13]`

After the network information is input into the file save and exit

Run `netplan apply` to update the network information on the system

Now after we also had to navigate to the systemd-resolved file to configure DNS resolution

`nano /etc/systemd/resolved.conf`

Add the networks current DNS address and secondary DNS address to the respective "DNS" and "FallbackDNS" lines

Close and save the file, then restart the systemd-resolved service

To finish configuration, edit the hostname file to change the systems hostname

`nano /etc/hostname`

After the change reboot the system to have it take effect

That's it for basic config, now we move on to installing ansible

[*******BE SURE TO CONFIG UTIL FIRST*******](https://github.com/DeanPalovich/TEAM3-journal/wiki/Milestone-2#util)

### Ansible installation and SSH

Install Ansible and its requirements using the apt command

`sudo apt install ansible sshpass python3-paramiko`

Create a new file within /etc/sudoers to allow the deployer user to elevate without a password

`nano /etc/sudoers/team3`

Add the line "deployer   ALL=(ALL)   NOPASSWD: ALL"

Save and exit the file

Create a new RSA key pair to be used between systems for SSH Pub Key Authentication

`ssh-keygen -f deployer_rsa`

Enter an appropriate passphrase when prompted

Utilize `ssh-copy-id` to copy the public key onto the systems needed, in this case DHCP1/2 and util

`ssh-copy-id -i deployer_rsa.pub deployer@util-team3`

After the key is copied onto all the corresponding systems, enable the SSH authentication agent and add time for the agent to authenticate keys

`eval $(ssh-agent)`

`ssh-add -t 10000 deployer_rsa`

After completion all systems with the copied RSA key should allow free (passwordless) access to the systems through SSH

## **UTIL**
### Config
Power on the system and log in

Navigate to `nmtui` and perform basic configuration as normal
* IP: 172.16.1.15/24
* DNS Servers: 172.16.1.12,13
* Gateway: 172.16.1.2
* Hostname: UTIL-TEAM3
* Search Domain: team3.local

Restart the system to apply changes and then add two new sudo users, one named deployer

### Joining Domain

To join UTIL to the domain I installed and utilized realm

To install realm, use yum and install realmd along with its dependencies

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

After successful installation, you can use the `realm join` command to join the system to a domain

`sudo realm join team3.local`

I also needed to edit an sssd config to allow AD users to login to the system 

Use `nano` on the file `/etc/sssd/sssd.conf` and add the following lines:

`override_homedir = /home/%d/%u`

`default_shell = /bin/bash`

After that close and save the file then restart the service with `systemctl`

This should successfully join the UTIL system to the domain

## **WKS1-2**
### DHCP Configuration
Navigate into the workstation

Head to the ethernet adapter options and click properties

Locate IPv4 and change the IPs and DNS to utilize DHCP to get appropriate addressing

Verify by checking `ipconfig /all` to see the DHCP server IP and new address
   
## Network Diagram:

![TEAM3 Local Network](https://user-images.githubusercontent.com/89813772/232334594-d181adcb-e330-4a4c-803e-52661e69fbbf.png)
