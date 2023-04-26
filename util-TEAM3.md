# util Configuration
## Milestone 1
N/A
## Milestone 2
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