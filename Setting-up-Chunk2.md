# How to Setup Chunk2 (Ubuntu)
All commands ran as root.

To begin installing MooseFS, you need to add their key to the system. This can be done with this command:
`wget -O - https://ppa.moosefs.com/moosefs.key | apt-key add -`


To actually add the repository, it is time to run this command:
`echo "deb [arch=amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`

Now run `apt update`. 

After this, the MooseFS chunkserver can be installed with the command: `apt install moosefs-chunkserver`

Now it is time to edit the mfschunkserver.cfg file and add the masterserver to the file so the chunkserver knows where to go. This is done with the command: `nano /etc/mfs/mfschunkserver.cfg`. In that file, make sure to set the MASTER_HOST variable to the DNS name or IP address of your masterserver, which in our case was "master-nicholas".


