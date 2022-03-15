## Configuring MooseFS Ubuntu 20.04 Clients

Add **DNS records** and **reverse-records** to your DNS manager for every clients hostname and coordinating address

test connectivity via pings to the master box, and 8.8.8.8, as well as google.com for DNS connectivity


**Add the MooseFS repository**  
`wget -O -https://ppa.moosefs.com/moosefs.key | apt-key add -`  
`echo "deb [arch-amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`

**Install MooseFS Client and Dependencies**  
`sudo apt install fuse libfuse2`  
`sudo apt install moosefs-client`  
update: ``sudo apt update`  
  
**Mount the Client to the MooseFS Filesystem**  
`mkdir -p /root/moosemount`  
`mfsmount /root/moosemount -H <hostname of master server>`  
A successfuly mount will return this:  
![image](https://user-images.githubusercontent.com/71033480/158446970-5f8d088a-bfee-41ad-a36b-a69edd2d9e33.png)


Mount an Apache2 client

in the /var/www/html/moosemount  directory: 

mfsmount /var/www/html/moose -H <hostname of master server> 

If successful, an output will display an accepted connection between master and client

The clients should now be visible within the MooseFS GUI dashboard






