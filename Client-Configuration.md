Given two new Ubuntu boxes: 

sign into default user

create a new user and password, and upgrade that user to have sudo privilege's 

- sudo adduser "example_username"

- passwd "example_username" 

- sudo usermod -aG sudo "example_username" 

logout of the default user and login to the newly created sudo user

Configure networks on client machines: 

Configure the 00-installer-config file in the /etc/netplan directory

