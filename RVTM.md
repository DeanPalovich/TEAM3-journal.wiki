| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1 | [1](https://github.com/DeanPalovich/TEAM3-journal/wiki/Milestone-1#dc1) , 2, 3, 4 |
| 1.1 |Derived - Connectivity testing for milestone 1. W1, W2, and MGMT1 should be able to get to internet resources via fw1 by name and IP Address  |1 |
| 2 | DHCP1 and DHCP2 should provide DHCP services to the LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release nd /renew from W1 and W2 | 5 |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain except for Windows workstations. This should be able to run interactive commands with all these systems. | 6 |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application name [insert a name for later] using the Ansible playbook| 7 |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
| --- | --- | --- |

