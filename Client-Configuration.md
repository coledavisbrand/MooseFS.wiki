Given two new Ubuntu boxes: 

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

test connectivity via pings to the master box, and 8.8.8.8, as well as google.com for DNS connectivity


