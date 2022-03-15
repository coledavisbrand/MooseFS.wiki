## Configuring MooseFS Ubuntu 20.04 Clients

Add **DNS records** and **reverse-records** to your DNS manager for every clients hostname and coordinating address

test connectivity via pings to the master box, and 8.8.8.8, as well as google.com for DNS connectivity


**Add the MooseFS repository**  
`wget -O -https://ppa.moosefs.com/moosefs.key | apt-key add -`  
`echo "deb [arch-amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`

**Install MooseFS Client and Dependencies**   
`sudo apt install fuse libfuse2`  
`sudo apt install moosefs-client`  
update: `sudo apt update`  
  
**Mount the directory to the MooseFS Filesystem**  
*Follow these steps for the clients without the apache2 web server. For the apache2 web server client, skip to the next step.  

`mkdir -p /mnt/mfs`  
`mfsmount /mnt/mfs -H <hostname of master server>`  
A successful mount will return this:  
![image](https://user-images.githubusercontent.com/71033480/158446970-5f8d088a-bfee-41ad-a36b-a69edd2d9e33.png)  
  
**Mount the directory on the apache2 client**  
`mfsmount /var/www/html/moose -H <hostname of master server>`  

You should now see the clients reflected in the _Mounts_ tab of the MooseFS Web GUI  
 
![image](https://user-images.githubusercontent.com/71033480/158449458-8fa4671d-a06c-44a4-be75-43aee45f3fb9.png)
