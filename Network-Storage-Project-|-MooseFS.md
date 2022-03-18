# MooseFS Installation and Configuration Guide
## Introduction
For this project our group consisting of Cole Davis-Brand, Nicholas Jones, Micah Kezar, and Zach Morin, configured MooseFS on a cluster of CentOS and Ubuntu 20.04 machines. The goal of this project was to deploy a Apache using a distributed file system as the storage. Our cluster required 7 different machines, 3 client machines, 2 chunkservers, 1 metalogger, and 1 master server. We also used mgmt01, which is a Windows 2016 Server with a GUI, as the interface to access the MooseFS web GUI.

**Sources**  
https://moosefs.com/blog/how-install-moosefs/  
https://moosefs.com/Content/Downloads/moosefs-3-0-users-manual.pdf  
https://burnhamforensics.com/2019/04/06/moosefs-build-and-installation-guide/  
### Cluster Architecture 
![image](https://user-images.githubusercontent.com/71033480/158438763-404a840c-163b-401f-9cc6-e53e89a7e0b1.png)
### Requirements and Networking
_master_ (10.0.5.50/24): CentOS 7  
_metalogger_ (10.0.5.51/24): CentOS 7  
_chunk1_ (10.0.5.52/24): CentOS 7  
_chunk2_ (10.0.5.53/24): Ubuntu 20.04  
_client1_ (10.0.5.54/24): Ubuntu 20.04  
_client2_ (10.0.5.55/24): Ubuntu 20.04  
_controller_* (10.0.5.90/24): Ubuntu 20.04  

*controller is client3, reused from a previous assignment, any Ubuntu 20.04 machine will work  

Make sure to add DNS records, this will allow you to use hostnames in config files. All boxes should be able to ping each other by hostname before you start configuring MooseFS

A client will need _apache2_ installed, pick one of the client machines and remember which one is hosting the Apache web server.  
To install _apache2_: `sudo apt update` then `sudo apt install apache2`

## Configuring the Master Server
**Add the MooseFS repository**  
`curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS`  
`curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo` 
   
**Install, enable and start the MooseFS Master Server with a Web GUI**  
install: `yum install moosefs-master moosefs-cgi moosefs-cgiserv moosefs-cli`  
enable: `systemctl enable moosefs-master`  
start: `systemctl start moosefs-master` 
   
**Add Firewall Rules to the allow MooseFS services to function**  
`firewall-cmd --zone=public --add-service=http --permanent`  
`firewall-cmd --zone=public --add-port=9419/tcp --permanent`  
`firewall-cmd --zone=public --add-port=9420/tcp --permanent`  
`firewall-cmd --zone=public --add-port=9421/tcp --permanent`  
`firewall-cmd --zone=public --add-port=9425/tcp --permanent`  
reload: `firewall-cmd --reload`  
  
**Navigate to the MooseFS Web GUI**  
Using a browser on mgmt01, navigate to the IP or hostname of the master server on port 9425.  
Example: _10.0.5.50:9425_ or _master-nicholas:9425_  
  
*The first time you access the web GUI you may be asked to enter the hostname of the master server  
  
![image](https://user-images.githubusercontent.com/71033480/158443730-85b31aab-8724-4966-98a4-79b40e8760bb.png)  


## Configuring the Metalogger  
**Add the MooseFS repository**  
`curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS`  
`curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo`  
  
**Install the MooseFS Metalogger**  
`yum install moosefs-metalogger`  
  
**Configure the Metalogger to point to the Master Server**  
change directories: `cd /etc/mfs`  
edit config file: `vi mfsmetalogger.cfg`  
Edit the MASTER_HOST line to reflect the hostname of the Master Server  
![image](https://user-images.githubusercontent.com/71033480/158869730-634b0967-807c-472a-a440-52fe0d1353c8.png)

**Enable and start the MooseFS Metalogger**  
enable: `systemctl enable moosefs-metalogger`  
start: `systemctl start moosefs-metalogger`  
  
**Add Firewall Rules to allow the MooseFS services to function**  
`firewall-cmd --zone=public --add-port=9422/tcp --permanent`  
reload: `firewall-cmd --reload`  

At this point you should be able to see the Metalogger that you just added to the cluster appear in the "Servers" tab of the MooseFS Web GUI  
## Configuring the CentOS 7 Chunkserver
All commands ran as root  
**Add the MooseFS repository**  
`curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS`  
`curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo`  

**Install the MooseFS Chunkserver**  
install: `yum install moosefs-chunkserver`  
  
**Configure the Chunkserver to point to the Master Server**  
change directories: `cd /etc/mfs`  
edit config file: `vi mfsmetalogger.cfg`  
Edit the MASTER_HOST line to reflect the hostname of the Master Server  
![image](https://user-images.githubusercontent.com/71033480/158869730-634b0967-807c-472a-a440-52fe0d1353c8.png)

**Create and Format a Partition on the Second Drive**  
Now that we've added our Chunkserver to the Master Server, we can go ahead and create and format a partition on the second drive.   
  
```
parted -l
parted --align optimal /dev/scb
(parted) mklabel gpt
(parted) mkpart mfschunks1 0% 100%
(parted) q
```
**Install the dependency**   
`yum install xfsprogs`  
`mkfs.xfs /dev/sdb1`  

**Edit _fstab_ config file**  
`vi /etc/fstab`  
Add the following TAB key separated values:  
```
/dev/sdb1/     /mnt/mfschunks1     xfs     defaults     0     0
```

**Create a directory, mount that directory, and then give permissions to the new directory**  
make directory: `mkdir /mnt/mfschunks1`  
mount directory: `mount /mnt/mfschunks1`  
change owner: `chown mfs:mfs /mnt/mfschunks1`  
change permissions: `chmod 770 /mnt/mfschunks1`  

**Edit _mfshdd_ config file with mountpoint**  
In _/etc/mfs/mfshdd.cfg_, add _/mnt/mfschunks1_ on a new line at the bottom of the file. This is our mountpoint.  
![image](https://user-images.githubusercontent.com/71033480/158872506-0025eaf8-0dcb-4a32-adf8-170e5bb8e241.png)  

**Enable and start the MooseFS Chunkserver**  
`systemctl enable moosefs-chunkserver`  
`systemctl start moosefs-chunkserver`  

**Check the status of the Chunkserver**  
`systemctl status moosefs-chunkserver`  
![image](https://user-images.githubusercontent.com/71364527/158443977-94ab0702-712f-42da-8f0f-71ce61fe83d0.png)  

At this point you should be able to see the Chunkserver that you just added to the cluster appear in the "Servers" tab of the MooseFS Web GUI  
## Configuring the Ubuntu 20.04 Chunkserver
All commands ran as root  

**Add the MooseFS key and repository**  
key: `wget -O -https://ppa.moosefs.com/moosefs.key | apt-key add -`   
repository: `echo "deb [arch-amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`  

**Install the MooseFS Chunkserver**  
`apt update`  
`apt install moosefs-chunkserver`  

**Configure the Chunkserver to point to the Master Server**  
change directories: `cd /etc/mfs`  
edit config file: `vi mfsmetalogger.cfg`  
Edit the MASTER_HOST line to reflect the hostname of the Master Server  
![image](https://user-images.githubusercontent.com/71033480/158869730-634b0967-807c-472a-a440-52fe0d1353c8.png)

Now it is time to set up the drive for use with MooseFS. To begin, use the command `parted -l` to list out drives on the system. In our case, the drive we were using was called "sdb" and was mounted at "/dev/sdb". After figuring out what drive to use, it is time to configure it for gpt and make it use xfs. This begins with the command: `parted --align optimal /dev/[DRIVE NAME]`. For us it was `parted --align optimal /dev/sdb`. This opens the parted command interface, where commands to configure the drive can be made. Type the following commands in that interface:

`mklabel gpt`  
`mkpart mfschunks2 0% 100%`  
`q`  

**Install Dependency**  
`apt install xfsprogs`  

**Format the new partition on sdb**  
`mkfs.xfs /dev/sdb1`  

**Edit _fstab_ config file**  
`vi /etc/fstab`  
Add the following TAB key separated values:  
```
/dev/sdb1/     /mnt/mfschunks2     xfs     defaults     0     0
```  

**Create a directory, mount that directory, and then give permissions to the new directory**  
make directory: `mkdir /mnt/mfschunks2`  
mount directory: `mount /mnt/mfschunks2`  
change owner: `chown mfs:mfs /mnt/mfschunks2`  
change permissions: `chmod 770 /mnt/mfschunks2`  

**Edit _mfshdd_ config file with mountpoint**  
In _/etc/mfs/mfshdd.cfg_, add _/mnt/mfschunks2_ on a new line at the bottom of the file. This is our mountpoint.  
![image](https://user-images.githubusercontent.com/71033480/158876723-1e4aaf09-75fd-440f-90c1-bf1c1a9ccbaa.png)

**Enable and start the MooseFS Chunkserver**  
`systemctl enable moosefs-chunkserver`  
`systemctl start moosefs-chunkserver`  

**Check the status of the Chunkserver**  
`systemctl status moosefs-chunkserver`  

At this point you should be able to see the Chunkserver that you just added to the cluster appear in the "Servers" tab of the MooseFS Web GUI  
## Configuring MooseFS Ubuntu 20.04 Clients  
**Add the MooseFS key and repository**  
key: `wget -O -https://ppa.moosefs.com/moosefs.key | apt-key add -`   
repository: `echo "deb [arch-amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`  

**Install the MooseFS Client and Dependencies**   
update: `sudo apt update`  
`sudo apt install fuse libfuse2`  
`sudo apt install moosefs-client`   
  
**Mount the directory to the MooseFS Filesystem**  
*Follow these steps for the clients without the apache2 web server. For the apache2 web server client, **skip** to the next step.  

`mkdir -p /mnt/mfs`  
`mfsmount /mnt/mfs -H <hostname of master server>`  
A successful mount will return this:  
![image](https://user-images.githubusercontent.com/71033480/158446970-5f8d088a-bfee-41ad-a36b-a69edd2d9e33.png)  
  
**Mount the directory on the apache2 client**  
`mfsmount /var/www/html/moosemount -H <hostname of master server>`  

At this point you should be able to see the client that you just added to the cluster appear in the "Mounts" tab of the MooseFS Web GUI  

![image](https://user-images.githubusercontent.com/71033480/158450101-7f83ea2c-1e22-49cb-8687-acc8d47ac753.png)  

Repeat this process for each client on your cluster

## Test the MooseFS functionality
Now that the entire cluster has been configured, test out the functionality by adding files to the mountpoints of one client, and then checking to see if that same file is in the mountpoint of the other clients in the cluster. If that file shows up, then you have configured MooseFS properly!

In our video demo we showed this exact functionality, and showed that when we created files on the client machines that did not have the apache2 web server installed, those files still showed up on the web server. We navigated to this web server from a browser to prove this.