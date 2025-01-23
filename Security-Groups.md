# Security Group

* A security group is a virtual firewall which is controlling the traffic to your EC2 instances.
* When you first launch an EC2 instance, you can associate it with one or more security groups.
* A Security group is the first defence against hackers.

# Some important points to remember:
* All inbound traffic is blocked by Default, i.e., you need to add the traffic such as HTTP, HTTPs, etc.
* All outbound traffic is allowed automatically.
* You can have any number of EC2 instances within a security group.
* You can have multiple security groups attached to EC2 instance./li>
* Security groups are stateful, i.e., if you create an inbound rule allowing traffic in, that traffic is automatically allowed back out again.

# AMI
* An AMI stands for Amazon Machine Images.
* An AMI is a virtual image used to create a virtual machine within an EC2 instance.
* You can also create multiple instances using single AMI when you need instances with the same configuration.
* You can also create multiple instances using different AMI when you need instances with a different configuration.
* It also provides a template for the root volume of an instance.

# AMI Lifecycle:
* First, you need to create and register an AMI.
* You can use an AMI to launch EC2 instances.
* You can also copy an AMI to some different region.
* When AMI is no longer required, then you can also deregister it.

# AMI Types
AMI
AMI is divided into two categories:

EBS - backed Instances
Instance Store - backed Instances
EBS - backed Instances
* EBS is nothing but a volume that provides you persistent storage.
* When you run an EC2 instance that provides you temporary storage, if you delete an EC2 instance then the data stored in the EC2 instance will also be deleted. To make a data persistent, Amazon provides an EBS Volume. If you launch an EC2 instance and want to make some data persistent, then you need to attach an instance with the EBS Volume so that your data would be available even on deleting an EC2 instance.
* When you launch an EC2 instance, it will always have a root device as an EBS Volume which makes the data persistent.*
* Therefore, we can say that when we delete an EC2 instance, then the data is available in a root device.
* In EBS - backed instances, you will be charged or billed for the storage of static data such as operating systems files, etc.
* The cost of adding the EBS Volume to an EC2 instance is minimal.

