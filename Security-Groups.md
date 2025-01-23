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

