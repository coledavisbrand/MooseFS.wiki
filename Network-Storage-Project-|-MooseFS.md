# MooseFS Installation and Configuration Guide
## Introduction
For this project our group consisting of Cole Davis-Brand, Nicholas Jones, Micah Kezar, and Zach Morin, configured MooseFS on a cluster of CentOS and Ubuntu 20.04 machines. The goal of this project was to deploy a Apache using a distributed file system as the storage. Our cluster required 7 different machines, 3 client machines, 2 chunkservers, 1 metalogger, and 1 master server. We also used mgmt01, which is a Windows 2016 Server with a GUI, as the interface to access the MooseFS web GUI.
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

Make sure to add DNS records, this will allow you to use hostnames in config files.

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
## Installing and Configuring CentOS 7 Chunkserver
**Add the MooseFS repository**  
`curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS`  
`curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo`  

**Install the MooseFS Chunkserver**  
install: `yum install moosefs-chunkserver`  
  
**Pointing the Newly Created Chunkserver to the Master Server**  
Now, we have to point the Chunkserver we created to the MooseFS Master server. This can be done by going into the .cfg for the MooseFS Chunkserver, and changing the MASTER_HOST variable to equal the name of our Master Host Server (in this case, master-nicholas).  
  
`cd /etc/mfs`  
`vi mfschunkserver.cfg`  
  
Once you're in the .cfg, go to the line listed below, and change the MASTER_HOST name  
![image](https://user-images.githubusercontent.com/71364527/158441387-d682714c-0260-4146-b897-399ec127d249.png)

**Creating and Formatting a Partition on the Second Drive**  
Now that we've added our Chunkserver to the Master Server, we can go ahead and create and format a partition on the second drive.   
  
```
parted -l
parted --align optimal /dev/scb
(parted) mklabel gpt
(parted) mkpart mfschunks1 0% 100%
(parted) q
```
Once that's done, we can go ahead and install the dependency:  
  
```
yum install xfsprogs
mkfs.xfs /dev/sdb1
```

Inside `/etc/fstab`, add the following TAB Key separated values:  

```
/dev/sdb1/     /mnt/mfschunks1     xfs     defaults     0     0
```

Next, let's create a mount directory, mount the newly created partition, and give MooseFS the ability to make changes:  
```
mkdir /mnt/mfschunks1
mount /mnt/mfschunks1
chown mfs:mfs /mnt/mfschunks1
chmod 770 /mnt/mfschunks1
```

In `/etc/mfs/mfshdd.cfg`, add `/mnt/mfs` on a new line at the bottom of the file. This is our mountpoint.  

**Starting the MooseFS Chunkserver**  
Lastly, all we have to do now is start our Chunkserver. 
```
systemctl enable moosefs-chunkserver
systemctl start moosefs-chunkserver
```
(Optional) But you can check the status of the Chunkserver using:
```
systemctl status moosefs-chunkserver
```
![image](https://user-images.githubusercontent.com/71364527/158443977-94ab0702-712f-42da-8f0f-71ce61fe83d0.png)

