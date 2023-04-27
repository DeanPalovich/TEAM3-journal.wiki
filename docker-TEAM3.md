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
to install docker you need to run a sudo update first 

      sudo apt update

then install the packages it belongs to 

      sudo apt install apt-transport-https ca-certificates curl software-properties-common

Then add the GPG key for the official Docker repository to your system:

      curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Add the Docker repository to APT sources:

      sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

This will also update our package database with the Docker packages from the newly added repo.
Make sure you are about to install from the Docker repo instead of the default Ubuntu repo: