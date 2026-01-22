**Introduction**  
AWS offers services to host things on such as storage, computing, network security, machine learning, ai and more  
Client makes a request, the server responds  
Server is **Amazon EC2**  
**(Amazon Elastic Compute Cloud/Virtual Server)**  
**User makes request, server validated, she gives a response**  
**Amazon only pays for what you use.**  
You can always change them whenever you want to use them.  
**Cloud Computing**  
**On-demand Delivery**  
Whenever you need 100 more servers, you will be able to modify it with one click, you don’t need to tell them in advance. If you don’t need it, you can return it immediatly and stop paying too much. It is really flexibile  
**Undifferentiated heavy lifting of IT**  
AWS Helps you with that.  
**You can access AWS immediatly through the internet**.  
With Pay-as-you-go pricing  
**Deployment Models**  
AWS offers multiple models such as,  
**Cloud-Based Deployment**  
You can migrate existing applications to the cloud, or/and design and build new applications in the cloud.  
You could create a applicaiton consisting of virtual servers, databases, and networking components that is fully dependand on the cloud.  
**On-Premisies Deployment - Private Cloud Deployment**  
You can have applicaitons that run on technology that is fully kep ton your data center, this is like a legacy infrastructure, it helps increase resource utilization  
**Hybrid Deployment**  
This approach is the best used in a number of situations, you could have legacy applications that are better maintained on premises, or government regulations that require your business to keep certrain records on premises.  
**Amazon EC2**  
AWS has secure datacenters purchased, online ready to use. You can use it when you need it, so it’s really flexible. You only pay for what you use. EC2 is a **Virtual Machine** with a **Hypervisor**.  
Multiple VM’s are runned on a server, and that is called Multitenancy. The **Hypervisor** isolates everything from other VM’s although they share resources/components. They are secure and seperated from each others.  
Amazon EC2 can be run on Windows or Linux. (just like installing a os on a vm itself)  
**Vertical Scaling**  
You can give it more CPU cores or RAM  
You can control the networking of Amazon EC2  
**Compute As A Service (CaaS)**  
**Amazon EC2 Instances**  
EC2 can be memory prioritzed, or general prioritze dependant on what you needs.  
**Amacon EC2 Purchase Options**  
On-Demand, whenever you need the servers, you can get a baseline or play around with it  
Savings Plans, measured in dollars per hour in a year or 3, can save 72% of your money  
Reserved Instances, you can commit a one or three year contact, where you can pay in 3 times in the times??  
Dedicated Hosts, physically dedicated to you. Nobody will share the components, so a whole server is yours  
**Elastic Load Balancing**  
Its a regional construct, say when you got 3 EC2’s, which run the same program and perform the same tasks, what if your requests only go to 1 EC2? Elastic load balacning helps to bring the load to all 3 vm’s and seperate them between each other, so that all waiting time is equal.  
If traffic gets too much, ELB still helps dividing the traffic, and if its less, then ELB will terminate the extra EC2 instances.  
**Messaging and Queueing**  
If application fails to send traffic to other applications, then they will cascade into failure, however, thats why theres some sort of buffer in the middle like a man in the middle, its called the message queue.  
Which are the following two…  
**Amazon SQS**  
SQS Allows you to send messages, store, receive them between software components. Without losing them.  
A buffer could be the SQS and a Payload is the Data contained within a message. Its protected as well.  
A SQS buffer contains the payload then  
**Amazon Simple Notification Service (Amazon SNS)**  
Is a publish/subscribe service. Subscribers can be web servers, email addresses, AWS Lambda Functions or others.  
Suppose you have a news letter, but one customer is interested in one topic of the news, SNS does this for you and links it. The subscriber can subscribe to a single or multiple topic.  
**AWS Lambda**  
Lambda allows you to upload your code into a Lambda Function  
Configure a Trigger, and the server waits for the trigger, once it confirms it automatically runs it, its done by AWS  
Its suited for running code less then 15 minutes, like backend perhaps the login page and stuff to handle login requests.  
**Compute Services**  
If you want to host traditional applications, have full access to the OS (windows/linux) Use EC2.  
For short running functions, service-oriented applications, event driven apps, without needing to manage the servers, look into AWS Lambda. AWS Lambda is Serverless computing  
If you want to run Docker Container-based workloads on AWS, you can use Amazon ECS or EKS  
After choosing you choose your platform  
Run it or EC2 which you manage or Fargate which manages for you  
**Amazon ECS**  
Amazon ES is a highly scalable, high performance container management system that enablers you to run and scale containerized apps on AWS. It supports Docker containers too.  
**Amazon EKS**  
The same as ECS but this is for Kubernetes, Kubernetes is like docker but open source.  
**Amazon’s CDN is called Amazon CloudFront**  
CDN = Content Delivery Service   **Amazon CloudFront uses Edge Locations to cache copies for faster content delivery.**  
**Amazon Route 53**  
This is a DNS server for amazon  
**API: Application Programming Interface**  
To interact with AWS servers, you can use the Management Console, the CLI, and the Software Development Kit  
**AWS Elastic Beanstalk**  
This helps you provision amazon EC2 environments, you can give it applicaiton code and desired configuration, and elastic beanstalks builds this for you. It also easily saves it for deploying easily. You don’t have to manage them seperatly while still giving vision over it  
**AWS CloudFormation**  
Allows you to use AWS services with code such as JSON or YAML tekst based documents. Just like Elastic Beanstalk. You can also use other aws resources, storage, machines, analystics etc.  
**Amazon Virtual Private Cloud (VPC)**  
Frontends have Public Subnets and backends have Private Subnets  
**A VPC is your own private network in AWS**   **Subnets** are chunks of ip adresses in your VPC that allow you to group resources together.  
**Internet Gateway**  
This is like a gate which allows traffic to go in your secured VPC. Its just like a front door!  
**Virtual Private Gateway**  
Allows private specific people to connect through your VPC  
**AWS Direct Connect**  
It allows a dedication direct fiber connection from your datacenter to AWS.  
You work with a direct connect partner to achieve this, so its like a physical cable going from your center to AWS covers all kinds network securitiy things  
**Your VPC** is like a fortress from clash of clans lol without permission.  
You have a Internet Gateway, but that only does one part of network security. AWS has more tools, that covers all  
Subnets are different nets in your VPCf thus remember incoming and outgoing traffic. (security group is in charge of this)  
A network ACL is a check to enter or leave the subnet, those are stateless, so it always checks and doesnt remember  
**Amazon Elastic Block Store (EBS)**  
Create Virtual Hard Drive (EBS Volumes) to attach to your EC2 machines. Data persists between ec2 instances starts and stops. Comes in different sizes and types.  
EBS has Snapshots, those are backups of your EC2 Instances  
**Amazon S3 (Simple Storage Service)**  
Files are stored in buckets. Aka directories  
You can upload maximum 5 TB of data. Version Control is involved too. You can control multiple directories and permission things.  
**S3 Standard has 99.99999999% of durability that its instact after a year**  
**Amazon S3 Static Website Hosting**  
Collection of HTML websites and assets into a bucket  
**S3 Standard-Infrequent Access**  
Requires rapid access  
**S3 One-Zone Infrequent Access**  
Stores data in one zone, lower storage price  
**S3 Intelligent Tiering**  
Ideal for data with unknown Or changing access patterns  
**S3 Glacier Instant Retrieval**  
Works well for archved data that requires immediatly access. Can retrieve objects within a few milliseconds.  
**S3 Glacier Flexible Retrieval**  
Archive data at a low cost  
**S3 Outpotsts**  
Creates S3 buckets on Amazon S3 outposts  
Easier to retrieve store and access data on AWS outposts.Write Once/Read Many (WORM?)  
**Amazon Elastic File System (Amazon EFS)**  
Shares system with users (multiple instances reading and writing simultaneously)  
Have multiple pc’s access files at the same time  
Linux File System  
Regional Resource (other regions can access this!)  
Automatically scales (thats cool!)  
**Amazon Elastic Block Store**  
Volumes attach to EC2 instances  
Availability zone level resource  
Need to be in the same availability zone to attach EC2 instances NOT REGIONAL!  
EBS does not scale according to size and is only a fixed amount  
**AWS supported databases**

- MySQL
- PostgreSQL
- Oracle
- Microsoft SQL server

And many more…  
**Amazon Relational Database Service (Amazon RDS)**  
You can store tables in it with addresses.  
This comes with benefits such as  
Automated Patching  
Backups  
Redundancy  
Failover  
Disaster Recovery  
**Amazon Aurora**  
Is a enterprise-class relational database. Up to five times faster than standard MySQL databases.  
Also cheaper  
MySQL  
PostgreSQL  
Data is replicated through facilitys  
Up to 15 read replicas  
Backups to Amazon S3  
Point-in-Time Recovery  
**Amazon DynamoDB**  
Key-Value pair  
NoSQL database  
A serverless database, no need to manage it/infrastructure  
Also a non-relational database. (RDS does have a relational database)  
You create tables with DynamoDB  
Data is organized into items and items have attributes. Add and remove attributes.  
No worry for scaling up and down  
Stores across availability zones  
Highly Performant, 1ms response time  
Highly Scalable   **Amazon Redshift**  
Data warehouse example  
Massively scalable, multiple petabytes  
Exabytes..?  
**Amazon Database Migration Service (Amazon DMS)**  
Can be from MySQL to Amazon RDS or MySQL  
Microsoft SQL to Amazon RDS for SQL Server  
Or Oracle to Amazon RDS for oracle  
Everything is compatibile between source and target  
Additional database services  
**Amazon DocumentDB (with mangoDB compatibility)**  
**Amazon Neptune (Graph Database/great for fraud detection)**  
**Amazon Managed Blockchain (100% banking solutions…)**  
**Amazon Quantum Ledger Database (Amazon QLDB)**  
**Database Accelerators**  
Adding Caching layers, improves readtime from milliseconds to microseconds  
**Amazon Elasticache (does this for you)**  
**Amazon DynamoDB Accelerator (DAX) improves read time for non-relational data**  
**AWS Shared Responsibility Model**  
Both parties are responsibile of amazons services  
Example: EC2 for example. EC2 must be secured and physical. Amazon is responsible for where EC2 lays  
AWS itself is responsible of this, network and hypervisor  
However, the customer is responsible after chosing your OS, you are a 100% responsible for this. Only you have the encryption key to login the root of the OS. AWS cannot enter your OS. The apps you run are yours to maintain, and your Data on top of it. This is under your control. Maybe you want them public,. Maybe not. AWS Provides everyone tools for the accessing of this.  
**AWS Identity and Access Management (AWS IAM)**  
You can make a IAM user (by default it has no permissions)  
You have to give them permission to do anything and give them access to only what they need.  
IAM policiy (JSON DOCUMENT)  
**AWS Organizations**  
Allows centralized management over accounts, hierachial groupings of accounts, aws service and api actions access control  
**Compliance**  
If you’re in the EU, make sure your program is in compliance with the GDPR  
If you make Health care apps in the us you make sure its in compliance with HIPAA  
AWS has datacenters build with the best infrastructure and complies with many compilances.  
**AWS Artifact**  
Application to help comply agains compilances  
**DDOS attack (Distrubeted Denial Of Service)**  
Enemy tries to overwhelm your application basically to deny anyone on your service  
Enemy gets group of robots  
**UDP Flood**  
User asks for information and server brings back a lot of information  
It will flood your server, and your system could go hijack from it  
**HTTP Level Attacks**  
Customers asking things but its all alot of bad hackers and a big army of enemies  
**SlowLoris Attack**  
Attacker pretends to have a terribily slow connection and other servers are waiting for the entire packet\  
**LLE attacks prevention**  
Solution? Security Groups! They operate at the AWS network level, not the EC2 network level. UDP attacks get shrugged off because of AWS network capacity  
**Slow Loris Attack Prevention**  
Elastic Load Balancer (AWS ELB) ( you will use this one remember from the start of the chapter)  
**AWS Shield with AWS WAF**  
Uses web application firewall to filter incoming traffic with the signatures of hackers. Can recognize evolving hackers  
**Additional Security Services**  
All DynamoDB tables are encrypted  
Amazon uses SSL connections to secure data being transfered over  
**Amazon Inspector**  
Helps improve security in your AWS applications by running scans, looks for best security practises  
**Amazon GuardDuty**  
Uses thread intelligent no malicous ip adresses machine learning to identify threats. Runs off EC2  
**Amazon CloudWatch**  
Amazon monitors metrics from your company. Cloudwatch can make specific metrics and give API calls.  
Amazon Cloudwatch Alarms are also a thing, they can trigger a action whenever a specific metric is hit.  
Amazon Cloudwatch Alarms is intregated with SNS (  
e  
Gain visibility into your applications, infrastructure and services  
**AWS CloudTrail**  
AWS Cloudtrail logs everything what a user does. Like a audit log!  
**AWS Trusted Advisor**  
Helps against Cost Optimization, Performance, Security, Fault Tolerance and service limits. This shows things that your programs have insufficient  
**AWS Marketplace**  
Find third-party software that runs on AWS  
**AWS Cloud Adoption Framework (AWS CAF)**  
Helps migrate your cloud and gives you advice to migrate to AWS.  
AWS CAF perspectives

- Business
- People
- Governance
- Platform
- Security
- Operations

**AWS CAF Action Plan**  
Helps guide your organization for cloud migration  
**The 6 R's of migration**  
**Rehosting** - Lift and Shift (Easy), pick the applications and move to AWS  
**Replatforming** - Lift Tinker and shift (make a few optimizations here, but not touching core code)  
**Retire** - Unused applications having replacement or not being used.  
**Retain** - Some applications are about to be depricated, but keep them for a short period. Only migrate what makes sense.  
**Repurchasing** - Ending licenses with bad vendors, and getting better cloud options.  
**Refactoring** - writing new code. Adding features or performance. The highest cost and most effort needed.  
**AWS Snow Family**  
**AWS Snowcone** - Device with 8tb of data and has Edge Comptuing (ec2 and greengrass) You can purchase it, copy data, and bring it back, and amazon will place it in for example a S3 bucket.  
**AWS Snowball Edge** - two versions, compute optimized or storage optimized. Fit into server racks, and can be clustured. Run AWS Lambda functions on it, EC2-compatible AMI's or AWS IoT Greengrass. Can be used for Image compression, video transcoding, industrial signaling.  
**AWS SnowMobile** - 45 foot shipped container pulled with a truck. 100 Petabytes, best for the largest migrations or data center shutdowns. Truck goes to your location, plugs in and appears as a network device. Very secure and has a security team.  
All snow family devices are secure and tamper-free. Everything is encrypted with 256-bit encryption keys. You can use AWS key management server with it.  
**VMWare Cloud on AWS** - one of the concepts to innovate with AWS  
**Amazon SageMaker -** deploy machine learning at any scale, train. Build custom models, with support of all populair open soruce frameworks. Also secure and works with analystics.  
**Amazon Augmented AI (Amazon A2I) -** machine learning platform, without needing PhD people to help  
**Amazon Lex** - the heart of Alexa. Helps build interactive chatbots.  
**Amazon Textract** - Extract text and data from document  
**AWS DeepRacer -** reinforcement learning, newest machine learning algorithms  
**AWS Ground Station** - satellite launcher via the cloud. Pay for what time you need.  
**Amazon Q Developer** - goes in your IDE and helps with code suggestions, comments of your existing code. Helps finding hard to find vulnerabilities, references best standards. Just like Copilot.  
**AWS Well-Architected Framework**  
Create a workload and generate a report of your architecture. Shows portentional issues and gives a plan how to architect using established best practices.  
Helps building secure high performance resillient and efficient infrastructure for your applications. Has six pillars for reviewing your architected framework.  
The six pillars are

- Operational Excellence - Focusses on running and monitoring systems to deliver business value.
- Security - Checks integrity of data, protects system by using encryption
- Reliability - focusses on recovery planning, for example Amazon DynamoDB Distruption or Amazon EC2 node failure.
- Performance Efficiency - using it and computing resources efficiently, helps choosing the best ec2 and memory needs.
- Cost Optimization - controlling where money is spend, checks if your server size is over the limit.
- Sustainability - minimizes environmental workloads. Reduces energy consumption and increases efficiency. Design architecture that reduce usage with the planet in mind

**AWS Cloud**  
AWS has alot of services to build solutions that scale, are flexible and reliable.