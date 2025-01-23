# Important points to be noted:
* Volumes exist on EBS. Volume is a Virtual Hard Disk which stores the operating system.
* Snapshots exist on S3. However if you look at a bucket and searches for the snapshots in a bucket, you will not be able to see the snapshots. Therefore, we can say that the snapshot has no visibility.
* Snapshots are a point in time copies of volumes. It's just like taking a photograph of the hard disk at a point of time.
* Snapshots are incremental means the blocks that have been changed since your last snapshot are moved to S3.
* The first snapshot always takes some time to create.
* To create a snapshot for Amazon EBS Volumes that serve as root devices, you should stop the instance before taking the snapshot.
* However, you can take a snapshot while the instance is running.
* You can create AMI from snapshots.
* You can change the EBS Volume size and storage type.
* The Volume will always be in the same availability zone as the EC2 instance.
* To move an EBS Volume from one region to another, take a snapshot of it, and then copy it to the new region.