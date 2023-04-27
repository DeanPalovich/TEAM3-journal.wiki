| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1 | [1](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-1-connectivity-testing), [2](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-2-redundant-ad) |
| 1.1 |Derived - Connectivity testing for milestone 1. W1, W2, and MGMT1 should be able to get to internet resources via fw1 by name and IP Address  | [1](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-1-connectivity-testing) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to the LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release nd /renew from W1 and W2 | [3](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-3-dhcp-redundancy) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain except for Windows workstations. This should be able to run interactive commands with all these systems. | [4](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-4-ansible-interconnection) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application name [insert a name for later] using the Ansible playbook| [5](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-5-ansible-application-deployment) |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [6](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-6-ad-infrastructure) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [7](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-7-linux-admins-creation-and-deployment) |
| 7 | Install docker and a wiki/application of your choice on docker. | [8](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-8-docker-application) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [9](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-9-group-policy-creation) |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | NA |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [9](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-9-group-policy-creation) |
| 11 | Use Ansible to install an apt-package. | [10](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-10-ansible-playbooks) |
| 12 | Use Ansible to install a yum package. | [10](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-10-ansible-playbooks) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [10](https://github.com/DeanPalovich/TEAM3-journal/wiki/RVTM#test-10-ansible-playbooks) |
| 14 | Use Ansible to add a new Windows domain user. | NA |

# Tests
## Test 1: Connectivity Testing
This test is to test network connectivity within and outside the network
* Log-on to WKS1 and open command prompt
* Utilize the ping and tracert commands to test connection

`ping 172.16.1.2`

`ping dc1-team3`

`tracert dc2-team3`

`ping www.google.com`

These commands will show the networks ability to communicate within and outside the network, by both address and name

**Expected Results**
![Capture](https://user-images.githubusercontent.com/89813772/234973890-c274bd6a-4db0-467c-ac26-d9a49773709d.PNG)
![Capture2](https://user-images.githubusercontent.com/89813772/234973908-10d96990-17a5-4ffa-b64a-9186e96ec31d.PNG)

## Test 2: Redundant AD 

* Log-in to WKS1
* Open Powershell
* Dictate which DC is being used by WKS1
> Run `Write-Host $env:LOGONSERVER`
* Power down the specified DC
* Reboot

**Expected Results**
![Capture5](https://user-images.githubusercontent.com/89813772/234973273-bf6b4d21-302d-4989-b4a5-f5e3be606f22.PNG)
![Capture6](https://user-images.githubusercontent.com/89813772/234974891-57306474-2176-4bb9-ab59-318e61d77a3e.PNG)

After powering down the first DC, name resolution and AD user logon should persist, as well as the logon server should change

## Test 3: DHCP Redundancy 
* Log-in to WKS1
* Open Powershell
* Run `ipconfig /all` to verify DHCP use
![Capture7](https://user-images.githubusercontent.com/89813772/234975301-49ffeb0a-985b-4bb7-ab99-f961b4f71e79.PNG)
* Power down the specified server
* Release and renew the DHCP lease

IPConfig should now show the second DHCP server and give the system another new address despite the original server being down.
![Capture8](https://user-images.githubusercontent.com/89813772/234975763-faaaa824-f272-4ff3-a67e-596fce57d7d0.PNG)

## Test 4: Ansible Interconnection
* Log-in to the Ansible Controller (MGMT2)
* Sign in as the "deployer" account
* Navigate to the ansible directory
* Verify the contents of the inventory file where the hosts are stored

**EX:**
![Capture9](https://user-images.githubusercontent.com/89813772/234978394-9baee8b0-7e5a-44a2-b4e8-17030d57df8f.PNG)

* Remain in the ansible directory
* Use the ansible command to run commands on the system via the inventory file

`ansible all -m ping -i inventory.txt`
`ansible all -a id -i inventory.txt`

* Make sure all connections are green
![Capture10](https://user-images.githubusercontent.com/89813772/234979121-24e01867-80d6-4f96-8ab0-d53662fd0c3a.PNG)

## Test 5: Ansible Application Deployment
We utilized ansible to install Nginx on this server
* Navigate into MGMT2 as "deployer"
* Access the ansible directory
* Verify the playbook to install Nginx is correct
![Capture11](https://user-images.githubusercontent.com/89813772/234979898-b8927abd-1761-4e9d-9838-a6d3d1640dc5.PNG)

* After verifying the playbook, navigate to Util and log-in
* Run `systemctl status` to verify Nginx is running correctly

![Capture12](https://user-images.githubusercontent.com/89813772/234980285-370e6075-f838-4ebe-8ad3-f0ad28a7b0b5.PNG)

## Test 6: AD Infrastructure 
* Log-in to MGMT1
* Access the AD Users and Computers database
* Within there should be all of your domain joined systems

![Capture13](https://user-images.githubusercontent.com/89813772/234981342-12565afe-2e54-4808-b009-4b1350833cc2.PNG)

* You can verify the domain name by clicking on the network icon in the bottom right

![Capture14](https://user-images.githubusercontent.com/89813772/234982614-ae500534-ba2d-4a2d-96cf-22e596d55179.PNG)

## Test 7: Linux-Admins Creation and Deployment
* Navigate to Users and Computers on MGMT1
* Click on the users tab and look for the group "Linux-Admins"
* Verify there is an AD user within the group

![Capture15](https://user-images.githubusercontent.com/89813772/234984687-01051fd6-695a-4823-a7c4-e62632995e41.PNG)

* Navigate over to Util (system we used)
* Log-in as specified AD user
* Run sudo -i to elevate and verify sudoers.d file

![Capture16](https://user-images.githubusercontent.com/89813772/234984727-b0416177-e9d9-4e25-bb89-cff706f4d890.PNG)

## Test 8: Docker Application
* Log-in to docker and navigate to the docker directory
* Verify the yaml file used to install the wiki

![Capture18](https://user-images.githubusercontent.com/89813772/234985648-5522bd6c-4fbc-4e90-8e86-500b95976bcc.PNG)

* Navigate to a WKS
* Go to a browser and query for dockers IP address

![Capture17](https://user-images.githubusercontent.com/89813772/234985631-29125c3a-4301-4c83-ba41-9d04bae4a8a7.PNG)

It should successfully display the default wiki page, verifying installation.
## Test 9: Group Policy Creation
* Navigate to Group Policy Manager in MGMT1
* Verify OU hierarchy as well as policy objects

### Remote Desktop GPO
* Navigate to WKS1
* Open to the settings
* Navigate to Remote Desktop setting
* Should be set to On with no ability to change it

![Capture19](https://user-images.githubusercontent.com/89813772/234987274-76d41a84-264f-4a47-aa03-e24c0ac97082.PNG)

* Open RDP
* Attempt a session to WKS2

![Capture20](https://user-images.githubusercontent.com/89813772/234987306-e7506623-fb3b-4a40-9a2c-f582cb6e931a.PNG)

### Wallpaper GPO
N/A

### File Redirect GPO
This GPO was meant to move the users profile and home directory onto a DFS share
* Log-in to WKS1 as one of the accounts specified in the scope of the GPO
* After logging in navigate to file explorer
* You should see a new Network Location to signify the new storage location

![Capture21](https://user-images.githubusercontent.com/89813772/234989668-0d9b1a79-f52e-4d73-b66d-bc6630680798.PNG)

* Navigate to a command prompt
* The users home directory should be the drive you specified to give to the file share in the GPO options

![Capture22](https://user-images.githubusercontent.com/89813772/234989692-043c19a7-3e4a-44fc-b984-f60313afb945.PNG)

## Test 10: Ansible Playbooks
### Added new Linux user via Ansible
* Navigate to MGMT2 and log-in as "deployer"
* Verify the playbook to add a user is created, we made a user named dan

![Capture23](https://user-images.githubusercontent.com/89813772/234991629-1b436995-f014-4a86-a26e-a62d9c099c22.PNG)

* Navigate to the system the user was added to (ours was Util)
* Log-in as the user and verify he was created along with his home directory

![Capture24](https://user-images.githubusercontent.com/89813772/234991642-16818c24-05d6-4d2b-ac15-8b14c21679fb.PNG)

### Install apt package with Ansible
* Navigate to MGMT2, where we installed the application
* Log-in as any user
* Use `systemctl status` to verify the service installed is running

![Capture25](https://user-images.githubusercontent.com/89813772/234992229-4d83f826-b5cc-4fc0-a4d5-8eb008321ffe.PNG)

