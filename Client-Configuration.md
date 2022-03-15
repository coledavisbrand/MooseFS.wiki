### Given two new Ubuntu boxes: 

sign into the Ubuntu default user and create a new user and password, and upgrade that user to have sudo privilege's 

- _sudo adduser "example_username"_

- _passwd "example_username"_ 

- _sudo usermod -aG sudo "example_username"_ 

**logout of the default user and login to the newly created sudo user**

### Configure network on client machine: 

Configure the **00-installer-config.yaml** file in the _/etc/netplan_ directory
![image](https://user-images.githubusercontent.com/71137013/158440557-c658081e-f780-44f7-ad88-2599daaa6a8c.png)

run a _netplan try_, and _netplan apply_ to test and apply the current network configuration

Add **DNS records** and **reverse-records** to your DNS manager for every clients hostname and coordinating address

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






