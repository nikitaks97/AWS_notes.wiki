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


## Compute Optimized (C Families)

Overview: High-performance processors for compute-intensive tasks.

Ideal For: High-performance web servers, scientific modeling, batch processing.

Examples:

C6g/C6i: Suitable for CPU-bound applications, high-performance computing (HPC).

## Memory Optimized (R, X, High Memory Families)

Overview: Large memory sizes for memory-intensive applications.

Ideal For: Real-time big data analytics, in-memory caches, high-performance databases.

Examples:

R6g/R5: Great for in-memory databases like Redis or Memcached.

X2idn/X2iedn: Designed for high-demand enterprise databases, SAP HANA.

## Accelerated Computing (P, G, Inf, Trn Families)

Overview: GPUs and custom hardware for parallel processing.

Ideal For: Machine learning, graphics rendering, computational chemistry.

Examples:

P4d/P3: Deep learning training and HPC applications.

G5/G4dn: Graphics-intensive applications, video transcoding, game streaming.

## Storage Optimized (I, D Families)

Overview: High, sequential read and write access to large data sets.

Ideal For: NoSQL databases, data warehousing, Elasticsearch.

Examples:

I4i/I3: High random I/O performance, low latency for transactional workloads.

D3/D2: Massive storage for big data, distributed file systems.

## High Memory Instances

Overview: Up to 24 TiB of memory.

Ideal For: In-memory databases, large SAP HANA workloads.

Example:

u-24tb1.112xlarge: Enterprise-grade applications requiring enormous memory.

## Choosing the Right Instance Family
## Selecting the appropriate instance family depends on:

Application Needs: Identify if your workload is CPU-intensive, memory-hungry, storage-dependent, or requires specialized hardware.

Performance Requirements: Determine the necessary performance level for optimal user experience.

Cost Considerations: Balance between performance and budget. Higher performance instances come at a higher cost.

## Example Scenarios:

Startup Launching a Web App:

Needs: Cost-effective instances with the ability to handle variable traffic.

Choice: T3a instances from the General Purpose family for burstable performance.

Data Analytics Company Processing Big Data:

Needs: High memory and storage throughput.

Choice: R5 instances for memory optimization or I3 for storage optimization.

AI Research Lab Training Deep Learning Models:

Needs: Powerful GPUs for training complex models.

Choice: P4d instances from the Accelerated Computing family.

# Tips for Optimal Selection
Benchmark Your Workloads: Run tests on different instance types to see real-world performance.

Use AWS Instance Advisor: AWS provides tools to recommend instance types based on your requirements.

Consider Future Growth: Choose an instance family that offers scalability options as your demands increase.

Leverage Spot Instances: For flexible workloads, use Spot Instances to reduce costs significantly.

Implement Auto Scaling: Automatically adjust the number of instances based on demand to optimize costs and performance.

Exploring Further
Specialized Instance Types:

Micro Instances: For very light workloads.

Bare Metal Instances: Provide your applications with direct access to the processor and memory resources.

### AWS Graviton2 Instances:

Overview: Powered by Arm-based AWS Graviton2 processors.

Benefits: Offer significant cost savings and performance benefits for certain workloads.

### Networking Features:

Enhanced Networking: Improves network performance by reducing latency and increasing packet per second (PPS) performance.

Elastic Fabric Adapter (EFA): For applications requiring high levels of inter-node communications, like HPC.

+-----------------------+----------------------+-------------------------------+
|   Instance Family     |   Primary Resource   |         Use Cases             |
+-----------------------+----------------------+-------------------------------+
| General Purpose       | Balanced CPU & Memory| Web servers, app servers      |
| (A, T, M)             |                      | Small & mid-size databases    |
+-----------------------+----------------------+-------------------------------+
| Compute Optimized     | High CPU performance | High-traffic front-end fleets |
| (C)                   |                      | Scientific modeling, gaming   |
+-----------------------+----------------------+-------------------------------+
| Memory Optimized      | Large memory size    | Big data analytics, caching   |
| (R, X)                |                      | Real-time processing          |
+-----------------------+----------------------+-------------------------------+
| Accelerated Computing | GPUs & specialized HW| Machine learning, HPC         |
| (P, G, Inf, Trn)      |                      | 3D rendering, inference       |
+-----------------------+----------------------+-------------------------------+
| Storage Optimized     | Local storage IOPS   | NoSQL DBs, data warehouses    |
| (I, D)                |                      | Log processing, analytics     |
+-----------------------+----------------------+-------------------------------+
| High Memory           | Massive memory sizes | SAP HANA, large in-memory DBs |
+-----------------------+----------------------+-------------------------------+


