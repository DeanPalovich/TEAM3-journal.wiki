# docker Configuration
## Milestone 1
N/A

## Milestone 2
Start by navigating to the file housing the netplan yaml file

nano /etc/netplan/"filename.yaml"

Add the corresponding network information below your network interface

      dhcp4: no

      addresses: [172.16.1.151/24]

      gateway4: 172.16.1.2

      nameservers:

        addresses: [172.16.1.12, 172.16.1.13]

After the network information is input into the file save and exit

Run netplan apply to update the network information on the system