### Given two new Ubuntu boxes: 

sign into default user

create a new user and password, and upgrade that user to have sudo privilege's 

- sudo adduser "example_username"

- passwd "example_username" 

- sudo usermod -aG sudo "example_username" 

logout of the default user and login to the newly created sudo user

Configure networks on client machines: 

Configure the 00-installer-config file in the /etc/netplan directory
![image](https://user-images.githubusercontent.com/71137013/158440557-c658081e-f780-44f7-ad88-2599daaa6a8c.png)

run a netplan try, and netplan apply to test the network configuration

Add DNS A-records and reverse-records to your DNS manager for every clients hostname and coordinating address

test connectivity via pings to the master box, and 8.8.8.8, as well as google.com for DNS connectivity


Configure and add MooseFS Repository with appropriate entry

wget -O -https://ppa.moosefs.com/moosefs.key | apt-key add -

echo "deb [arch-amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list

Install MooseFS Client and Dependencies

- sudo apt install fuse libfuse2
- sudo apt install moosefs-client

It may be necessary to issue a apt update

Mount the Client to the MooseFS Filesystem

mkdir -p /root/moosemount

mfsmount /root/moosemount -H <hostname of master server>

If successful, an output will display an accepted connection between master and client

Mount an Apache2 client

in the /var/www/html/moosemount  directory: 

mfsmount /var/www/html/moose -H <hostname of master server> 

If successful, an output will display an accepted connection between master and client

The clients should now be visible within the MooseFS GUI dashboard






