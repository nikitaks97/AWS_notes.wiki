# What is EBS?
* EBS stands for Elastic Block Store.
* EC2 is a virtual server in a cloud while EBS is a virtual disk in a cloud.
* Amazon EBS allows you to create storage volumes and attach them to the EC2 instances.
* Once the storage volume is created, you can create a file system on the top of these volumes, and then you can run a database, store the files, applications or you can even use them as a block device in some other way.
* Amazon EBS volumes are placed in a specific availability zone, and they are automatically replicated to protect you from the failure of a single component.
* EBS volume does not exist on one disk, it spreads across the Availability Zone. EBS volume is a disk which is attached to an EC2 instance.
* EBS volume attached to the EC2 instance where windows or Linux is installed known as Root device of volume.

# EBS Volume Types:

Amazon EBS provides two types of volume based on price and performance:

 # SSD backed volumes

SSD stands for solid-state drive.
It is a general purpose storage.
It supports upto 4000 I/O .
SSD storage is very high performing but it is quiet expensive compared to HDD 
SSD volumes are more suitable for transactional workloads such as frequent read/write ops with smnall I/O ,where performance attribute is IOPS.

# SSD is further classified into two parts:

General Purpose SSD : 

* It is also called GP2.
* It is both cost effective and high performance.
* You can get a ratio of 3 IOPS per GB with up to 10,000 IOPS and the ability to burst up to 3000 IOPS for an extended period of time for volumes at 3334 GiB and above. For example, if you get less than 10,000 IOPS, then GP2 is preferable as it gives you the best performance and price.

Provisioned IOPS SSD : 

* It is very high performance mainly used for intense applications , relational databases.
* It is designed for I/O intensive applications such as NOSQL databases.
* It is used when we require more than 10,000 IOPS.

# HDD

* HDD is Hard Disk Drive.
* The size is between 1gb to 1TB.
* It can support 100 IOPS which is very low.

# Throughput Optimized HDD (st1):

* Also known as STI.
* It is a low cost HDD designed those applications that require throughput upto 500MB/s.
* Used in applications where the data needs to be accessed frequently.
* Big Data, data warehouse,Log processing etc.
* It cannot be a boot volume, so it contains some additional volume.
*  For example, if we have Windows server installed in a C: drive, then C drive cannot be a Throughput Optimized Hard disk, D: drive or some other drive could be a Throughput Optimized Hard disk.
* Size of throughput hard disk can be 500 GiB to 16 TiB.
* Supports upto 500 IOPS.
# Cold HDD (sc1):

* Also known as sc1.
* It is lowest cost storage which is designed for applications where the workloads are infrequently accessed.
* It is mainly used for file server.
* It cannot be a boot volume.
* Size can be 500 Gib to 16 TiB.
* Supports upto 250 IOPS.

# Magnetic Volume:

* It is the lowest cost storage among all EBS volumes per gb.
* Ideal for applications where the data is accessed infrequently.
* It is useful where the lowest cost is important.
* Magnetic volume is the only hard disk that can be booted. Therefore, its a boot volume.


