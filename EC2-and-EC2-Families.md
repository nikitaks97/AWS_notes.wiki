* Welcome to the AWS_notes wiki!

*  EC2 is a web service that provides resizable compute capacity in the cloud.
*  Amazon EC2 reduces the time required to obtain and boot new user instances to minutes rather than in older days, if you need a server then you had to put a purchase order, and cabling is done to get a new server which is a very time-consuming process.
*  Now, Amazon has provided an EC2 which is a virtual machine in the cloud that completely changes the industry.
*  You can scale the compute capacity up and down as per the computing requirement changes. Amazon EC2 changes the economics of computing by allowing you to pay only for the resources that you actually use.
*  Rather than you previously buy physical servers, you would look for a server that has more CPU capacity, RAM capacity and you buy a server over 5 year term,
*  Amazon EC2 provides the developers with the tools to build resilient applications that isolate themselves from some common scenarios.
 * EC2 PRICING OPTIONS
 ** ON DEMAND**

*  On Demand It allows you to pay a fixed rate by the hour or even by the second with no commitment.
*  Linux instance is by the second and windows instance is by the hour.
*  On Demand is perfect for the users who want low cost and flexibility of Amazon EC2 without any up-front investment or long-term commitment.
*  It is suitable for the applications with short term, spiky or unpredictable workloads that cannot be interrupted.
*  It is useful for the applications that have been developed or tested on Amazon EC2 for the first time.
*  On Demand instance is recommended when you are not sure which instance type is required for your performance needs.
* ** Reserved**
*  It is a way of making a reservation with Amazon or we can say that we make a contract with Amazon. The contract can be for 1 or 3 years in length. In a Reserved instance, you are making a contract means you are paying some upfront, so it gives you a significant discount on the hourly charge for an instance. 
* It is useful for applications with steady state or predictable usage. 
* It is used for those applications that require reserved capacity. 
* Users can make up-front payments to reduce their total computing costs.

TYPES OF RESERVED INSTANCES:


* Standard reserved instances -  It provides a discount of upto 75% off on demand. Useful for applications in steady state.
* Convertible reserved instances- It provides a discount of upto 54% of f on demand. Useful for applications in steady state.
* It provides the feature that has the capability to change the attributes of RI as long as the exchange results in the creation of Reserved Instances of equal or greater value.
* Scheduled reserved instances - Scheduled Reserved Instances are available to launch within the specified time window you reserve.
It allows you to match your capacity reservation to a predictable recurring schedule that only requires a fraction of a day, a week, or a month.


SPOT INSTANCES:

what is spot instance in AWS?
* A Spot Instance in AWS (Amazon Web Services) is a spare Amazon Elastic Compute Cloud (EC2) instance that you can bid on to run your applications. 
* Spot Instances are typically available at a lower price compared to On-Demand instances, but they come with the caveat that AWS can reclaim them if it needs the capacity back.
*  They’re a cost-effective option for workloads that can handle interruptions, such as batch processing, data analysis, and development/testing environments.
* Spot instances are helpful in running applications that have flexible start and end time.

DEDICATED HOST:

* An AWS Dedicated Host is a physical server fully dedicated to running your EC2 instances.
*  Unlike standard EC2 instances where the underlying hardware is shared with other AWS customers, a Dedicated Host provides you with more control and visibility over the hardware your instances are running on.
* The physical EC2 server is the dedicated host that can help you to reduce costs by allowing you to use your existing server-bound software licenses.
*  For example, Vmware, Oracle, SQL Server depending on the licenses that you can bring over to AWS and then they can use the Dedicated host.

Key benefits of using Dedicated Hosts:

Compliance and Regulatory Requirements: Helps meet strict compliance requirements that mandate physical isolation.

Software Licensing: Allows you to use your own software licenses, which can lead to cost savings.

Control and Visibility: Provides insight into the number of sockets, cores, and host-level maintenance, aiding in capacity planning.


# EC2 FAMILIES:
* Amazon Elastic Compute Cloud (EC2) provides scalable computing capacity in the cloud. To cater to different computing needs, EC2 instances are grouped into instance families, each designed for specific workloads. 
* Think of these families as different types of vehicles: you choose a motorcycle for quick solo trips, a sedan for family outings, and a truck for hauling goods. Similarly, you select an instance family based on your application's requirements.

## The Main EC2 Instance Families

General Purpose (A, T, M Families)

Overview: Balanced resources—compute, memory, and networking.

Ideal For: Applications with a mix of these resources.

Examples:

T4g/T3: Burstable performance instances for websites, dev environments.

M6i/M5: Versatile for small and mid-size databases, backend servers.





