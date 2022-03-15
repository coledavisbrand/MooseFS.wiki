# How to Setup Chunk2 (Ubuntu)
All commands ran as root.

To begin installing MooseFS, you need to add their key to the system. This can be done with this command:
`wget -O - https://ppa.moosefs.com/moosefs.key | apt-key add -`


To actually add the repository, it is time to run this command:
`echo "deb [arch=amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list`

Now run `apt update`. 
