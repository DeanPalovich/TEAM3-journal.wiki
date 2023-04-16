| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1 | 1, 2 |
| 1.1 |Derived - Connectivity testing for milestone 1. W1, W2, and MGMT1 should be able to get to internet resources via fw1 by name and IP Address  |1 |
| 2 | DHCP1 and DHCP2 should provide DHCP services to the LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release nd /renew from W1 and W2 | 5 |