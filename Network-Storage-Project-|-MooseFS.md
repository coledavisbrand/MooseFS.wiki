# MooseFS Installation and Configuration Guide
## Introduction
For this project our group consisting of Cole Davis-Brand, Nicholas Jones, Micah Kezar, and Zach Morin, configured MooseFS on a cluster of CentOS and Ubuntu 20.04 machines. The goal of this project was to deploy a Apache using a distributed file system as the storage. Our cluster required 7 different machines, 3 client machines, 2 chunkservers, 1 metalogger, and 1 master server. We also used a Windows 2016 Server with a GUI as the interface in which we accessed the MooseFS web GUI.
### Requirements and Networking
**master** (10.0.5.50/24): CentOS 7  
**metalogger **(10.0.5.51/24): CentOS 7  
**chunk1 **(10.0.5.52/24): CentOS 7  
**chunk2 **(10.0.5.53/24): Ubuntu 20.04  
client1 (10.0.5.54/24): Ubuntu 20.04  
client2 (10.0.5.55/24): Ubuntu 20.04  
controller* (10.0.5.90/24): Ubuntu 20.04  

*controller is client3, reused from a previous assignment, any Ubuntu 20.04 machine will work