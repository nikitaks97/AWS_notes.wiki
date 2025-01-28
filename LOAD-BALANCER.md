# What is Load Balancer?

Load Balancer is a virtual machine or appliance that balances your web application load that could be Http or Https traffic that you are getting in. It balances a load of multiple web servers so that no web server gets overwhelmed.

![image](https://github.com/user-attachments/assets/ece31edc-abda-4723-a1ba-bee222e7f241)

# Application Load Balancer

* An Amazon Web Services (AWS) launched a new load balancer known as an Application load balancer (ALB) on August 11, 2016.
* An Application Load Balancer operates at the request level (Layer 7), routing traffic to targets such as EC2 instances, containers, and IP addresses based on the content of the request.
*  It's ideal for advanced load balancing of HTTP and HTTPS traffic, making it great for modern application architectures like microservices and container-based applications
* It is operated at Layer 7 of the OSI Model.
* Application load balancers are intelligent, sending specific requests to specific web servers.

# Network Load Balancer 

* AWS is a powerful tool for handling large amounts of traffic at the connection level (Layer 4). 
* It can balance TCP, UDP, and TLS traffic and is designed for scenarios that require ultra-low latency. 
* The NLB is perfect for handling millions of requests per second while maintaining high throughput and sub-millisecond latencies.
It is operated at the Layer 4 of the OSI model.
* It makes routing decisions at the transport layer (TCP/SSL), and it can handle millions of requests per second.
* When a load balancer receives a connection, it then selects a target from the target group by using a flow hash routing algorithm. It opens the TCP connection to the selected target of the port and forwards the request without modifying the headers.
* It is best suited for load balancing the TCP traffic when high performance is required.

Here are some key features of Network Load Balancer:

* High Throughput: Can handle millions of requests per second.

* Low Latency: Offers ultra-low latency for high-performance applications.

* Static IP: Each NLB provides a single static IP per Availability Zone, which can simplify your network configuration.

* Zonal Isolation: NLBs are resilient to zone failures, ensuring high availability.

* TLS Termination: Offloads TLS encryption and decryption from your applications.


# Classic Load Balancer

* A Classic Load Balancer (CLB), also known as the Elastic Load Balancer (ELB), is one of the oldest and most basic types of load balancers offered by AWS.
*  It operates at both the request level (Layer 7) and connection level (Layer 4), making it versatile but not as feature-rich as the newer Application Load Balancer (ALB) and Network Load Balancer (NLB).
* It routes the traffic between clients and backend servers based on IP address.
* For example, an Elastic Load balancer receives a request from a client on TCP port 80, it will then routes the request to a specified port of backend servers. The port on which the Load Balancer routes to the target server will be having port number 80. The backend server will then send the requested data back to the ELB, which will then forward the Backend server reply to the client. According to the client's perspective, the request has been fulfilled by the ELB, not by the backend server.
* Classic Load balancers are legacy Elastic load balancers.
* It can also be used for load balancing the HTTP or HTTPs traffic and use layer 7-specific features, such as X-forwarded and sticky sessions.
* You can also use the Layer 4 load balancing for applications that rely purely on the TCP protocol.

# Load Balancer Errors

# Classic Load Balancer
* If you get an error 504, this is a gateway timeout error. A Load balancer is still available, but it has a problem in communicating with the EC2 instance. If your application stops responding, the ELB (Classic Load Balancer) responds with a 504 error. This means that the application is having issues and it could be either at the web server layer or the Database layer.

In order to troubleshoot where the application is failing, and scale it up or out where possible.

X-Forwarded-For-Header

The X-Forwarded-For-Header is used to determine the IP address of a client when you use a classic load balancer.

# Working of X-Forwarded-For-Header

* A user is on the Ipv4 address, i.e., 124.12.3.23.
* A user is sending a request to the classic load balancer which in turn folded the request into an EC2 instance. An EC2 instance is going to use the private address, i.e., 10.0.0.23 and this is the only address which is seen by an EC2 instance.
* An EC2 instance is capturing only private address as Classis Load balancer encompasses the Public IP address. The public address is needed as it provides valuable information such as "who are using your website".
* An EC2 instance gets the Ipv4 address in the form of X-Forwarded-For request Header from the Classic load balancer.


![image](https://github.com/user-attachments/assets/c7eda9e1-452c-45b4-ada5-1ec21a30bb3d)



A Gateway Load Balancer is a type of load balancer designed to distribute traffic across multiple virtual appliances, such as firewalls, intrusion detection systems, and deep packet inspection systems. It operates at the network layer (Layer 3) of the OSI model, listening for all IP packets across all ports and forwarding traffic to the specified target group1.

Key Features:
Transparent Network Gateway: Acts as a single entry and exit point for all traffic.

# Gateway Load Balancer

Traffic Distribution: Distributes traffic while scaling virtual appliances with demand.

Flow Stickiness: Maintains flow stickiness to a specific target appliance using 5-tuple (default), 3-tuple, or 2-tuple.

Protocol Support: Uses the GENEVE protocol on port 6081 for communication.

Private Connectivity: Uses Gateway Load Balancer endpoints for secure traffic exchange across VPC boundaries.

Benefits:
Scalability: Automatically scales virtual appliances based on demand.

Availability: Monitors the health of registered targets and routes traffic only to healthy ones.

Cost Management: Helps manage costs by scaling resources as needed.

Operational Efficiency: Reduces operational overhead by centralizing third-party virtual appliances.

Use Cases:
Firewalls

Intrusion Detection and Prevention Systems

Deep Packet Inspection Systems

DDoS Protection

Traffic Mirroring



