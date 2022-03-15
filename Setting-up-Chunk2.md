# How to Setup Chunk2 (Ubuntu)
All commands ran as root.

## Setting up the Ubuntu Box (Networking)
Run the command `nano '/etc/netplan/00-installer-config` and replace the info with this:
![image](https://user-images.githubusercontent.com/71420491/158445769-41f77fec-1ff2-41dd-9b18-24a6ad274b8f.png)
Just replace the relevant IP addresses and domain. After saving that, run `netplan apply`.

## Beginning MooseFS Installation
To begin installing MooseFS, you need to add their key to the system. This can be done with this command:
`wget -O - https://ppa.moosefs.com/moosefs.key | apt-key add -`


To actually add the repository, it is time to run this command:
`echo "deb [arch=amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`

Now run `apt update`. 

After this, the MooseFS chunkserver can be installed with the command: `apt install moosefs-chunkserver`

## Configuring MooseFS Chunkserver and Drives

Now it is time to edit the mfschunkserver.cfg file and add the masterserver to the file so the chunkserver knows where to go. This is done with the command: `nano /etc/mfs/mfschunkserver.cfg`. In that file, make sure to set the MASTER_HOST variable to the DNS name or IP address of your masterserver, which in our case was "master-nicholas".

Now it is time to set up the drive for use with MooseFS. To begin, use the command `parted -l` to list out drives on the system. In our case, the drive we were using was called "sdb" and was mounted at "/dev/sdb". After figuring out what drive to use, it is time to configure it for gpt and make it use xfs. This begins with the command: `parted --align optimal /dev/[DRIVE NAME]`. For us it was `parted --align optimal /dev/sdb`. This opens the parted command interface, where commands to configure the drive can be made. We then used the following commands:

`mklabel gpt`

`mkpart mfschunks2 0% 100%`

`q`

This gets you back out of parted. Now it is time to configure it for xfs by first installing xfsprogs with `apt install xfsprogs`. Then from there, format the new partition on sdb or what have you, with the command: `mkfs.xfs /dev/sdb1`

Now it is time to add the new entry to the fstab file by using the command `nano /etc/fstab` and adding a new line at the bottom that looks like this:
![image](https://user-images.githubusercontent.com/71420491/158443320-6968dfb8-d5d0-4cf5-89c3-38dc1a7b77a4.png) (Those are tabs in between each value.)

Now it is time to create a mount point for the drive. This done by simply creating a directory with tehe same name as given in the parted section. So for us, it was creating the directory `mkdir /mnt/mfschunks2`. After that, mount the drive with the command, `mount /mnt/mfschunks2`. Now all that is left is to give privileges, edit the mfshdd.cfg file, and start/enable the daemon.

To give privileges, run the following commands: 

`chown mfs:mfs /mnt/mfschunks2`

`chmod 770 /mnt/mfschunks2`

Then to add the mount points in the /etc/mfs/mfshdd.cfg file. This is done by editing it with nano, and then appending the directory path for the mount points, which in our case was "/mnt/mfschunks2".

## Starting MooseFS Chunkserver

Ending it all off with simply starting and enabling the daemon, with the commands:

`systemctl start moosefs-chunkserver.service`

`systemctl enable moosefs-chunkserver.service`


