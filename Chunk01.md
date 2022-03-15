## Configuring the MooseFS Repository
First things first, we have to set up the repos for MooseFS. You can do this with these two commands:

`curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS`

`curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo`

## Installing the MooseFS Chunkserver
Next, to install the Chunkserver, type in the command:
`yum install moosefs-chunkserver`

## Pointing the Newly Created Chunkserver to the Master Server
Now, we have to point the Chunkserver we created to the MooseFS Master server. This can be done by going into the .cfg for the MooseFS Chunkserver, and changing the MASTER_HOST variable to equal the name of our Master Host Server (in this case, master-nicholas).
The commands needed are: 

`cd /etc/mfs`

`vi mfschunkserver.cfg`

Once you're in the .cfg, go down to the line listed below, and change the MASTER_HOST name
![image](https://user-images.githubusercontent.com/71364527/158441387-d682714c-0260-4146-b897-399ec127d249.png)

## Creating and Formatting a Partition on the Second Drive
Now that we've added our Chunkserver to the Master Server, we can go ahead and create and format a partition on the second drive. This can be done using the following commands:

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

In `/etc/mfs/mfshdd.cfg`, add `/mnt/mfs` on a new line somewhere in the file.

## Starting the MooseFS Chunkserver
Lastly, all we have to do now is start our Chunkserver, and hope it works. 
```
systemctl enable moosefs-chunkserver
systemctl start moosefs-chunkserver
```
(Optional) But you can check the status of the Chunkserver using:
```
systemctl status moosefs-chunkserver
```
![image](https://user-images.githubusercontent.com/71364527/158443977-94ab0702-712f-42da-8f0f-71ce61fe83d0.png)

