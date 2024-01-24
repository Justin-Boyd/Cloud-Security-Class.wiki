# Cloud Computing Fundamentals

## The Cloud

* The “cloud” is a term that refers to the public internet.
* Networks not based on the internet that host devices or services in remote locations, may also be associated with the term “cloud”.

## What is Cloud Computing?

* Cloud computing is the concept of creating a service that is hosted on the internet.
* Many computing services that operated locally (on-premises) in the past, now operate remotely (off-premises), from within the cloud.

## History of Cloud Computing

* Distributed Computing was the earliest form of cloud computing.
* In 1961, MIT developed the Compatible TimeSharing System (CTSS).
* CTSS distributed the resources of a single machine for simultaneous multiple user access.

## Why Cloud Computing?

* Cloud computing offers several benefits that are not included in other solutions.
  * Scalability  -  Cloud resources are scalable, and can be expanded according to the requirements.
  * Flexibility  -  Accessible online, from all over the world (based on user permissions).
  * Integration  -  Allows multiple resources to be combined into a single system.
  * Fast Access  -  Easy setup and configuration, compared with servers.
  * Lower Cost  -  Pay per use.
  * Simplicity  -  Eliminates the need to set up a server, storage, data backup, battery backup, etc.

## Service Models

* A migration work plan must be followed, to avoid errors.
* Specifies environment distribution (which XaaS services will be migrated).
* XaaS is short for Anything as a Service, which refers to all types of products that can be provided via the cloud.

* DaaS: Desktop as a Service
  * Hosting an OS on a virtual machine
  * Providing desktop interfaces for users

* DRaaS: Disaster Recovery as a Service
  * Replication of servers to the cloud
  * Acts as a failover solution

* SaaS: Software as a Service
  * Running software off-premises
  * Dropbox, Gmail, Office365

* IaaS: Infrastructure as a Service
  * Maintaining a server on a cloud-based VM
  * Provides virtual resources

* PaaS: Platform as a Service
  * Creation of platforms for applications
  * Excellent solution for developers
  * Eliminates platform maintenance

## Shared Security Responsibilities

![Shared Security Responsibilities](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/Shared%20Security%20Responsibilities.png)

* Cloud Provider: Responsible mainly for infrastructure, in accordance with the service plan.
*  Client: Responsible for data and accountability within the framework of the service plan (data, OS, apps, etc.).

## Deployment Models

* Public Cloud
  * Uses provider resources
  * Hosts services open to others

* Private Cloud
  * Separate for each customer
  * Private customizable environment
  * Offers a higher level of reliability

* Hybrid Cloud
  * Public and private models combined
  * Running apps interchangeably, privately, or publicly

## Cloud Migration Considerations

1. Resources: Determine if the resources match the needs.
2. Licensing: Determine if additional licensing is required.
3. Performance: Determine the most appropriate scalability option.
4. Migration Order: Determine the best migration plan and method.
5. Training: Implement employee training for the new cloud-based environment.
6. Cost Evaluation: Determine cost efficiency for transition periods.

## Cloud Computing Vendors

* Amazon Web Services
  * A subsidiary of Amazon that provides cloud computing to governments and companies on a pay-as-you-go basis.

* Microsoft Azure
  * Supports many programming languages.
  * Enables management via cloud-based PowerShell implementation.

* Google Cloud Platform
  * Runs on the same infrastructure used for Google’s end-user products.

## Cloud-Based Platform Standards

* Cloud Providers: Sticking to the Rules
  * Follow industry standards
  * Disclose performance-related information
  * Monitor resource usage
  * Verify claims
  * Create productivity-enhancing products

## Amazon Web Services

![Amazon Web Services](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/Amazon%20Web%20Services.png)

* Amazon’s cloud platform offers Elastic Compute Cloud (EC2), Simple Storage Service (S3), and other services.
* Excellent way to explore and practice cloud concepts.
* Free Tier services require monitoring by the user to prevent accidental billing.

## EC2 Free Tier

* Amazon’s AWS EC2 can be used for 750 free hours.
* Linux/Windows t2.micro instances.
* Lasts for 12 months.
* Monthly renewal.
* If the free limits are exceeded, AWS will begin charging for usage.

# Cloud Security Fundamentals

## Security Scope and Responsibilities

* Cloud-Based Security
  * Consider security responsibilities prior to migration.
  * Provider should inform the client about security measures and standards.
  * Client needs to understand the service deployment scheme.
* These requirements apply to both private and public cloud services.

## Cloud-Based Security Essentials

* Cloud security concerns:
  * Governance
  * Disaster recovery
  * Data security
  * Availability
* Choose a security model and implement it.

## Security Threats in the Cloud

* Threat Forecast: Cloudy
  * Security is a primary concern of cloud-based computing.
  * Take all potential threats seriously!

* Data Breaches
  * Sensitive data in the cloud
  * A top concern for cloud users

* DDoS Attacks
  * Distributed Denial-of-Service
  * Disrupt operations and cause resource failures

* Unsecure APIs
  * Application Programming Interface
  * May be an entry point to a system

* Exploits
  * Malicious programs
  * Multiple implementations

* Account Hijacking
  * Hijacking accounts in apps or services

## Security Models

* Deterrent Controls
  * Discourage attackers from taking action
  * Implement trespass signs

* Preventive Controls
  * Eliminate potential vulnerabilities
  * Implement strong user authentication methods

* Detective Controls
  * Identify and react to events
  * Signal events that should be addressed

* Corrective Controls
  * Reduce incident impact
  * Automatically rebuild systems

# AWS Billing

## Cloud Service Payment

* Cloud services are rarely free.
* Some providers allow limited free usage.
* Some services are offered as pay-per-use.

## AWS Alerts

![AWS Alerts](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/AWS%20Alerts.png)

* AWS provides some free services to users.
* The services have limitations that may end over time, and then require a fee for continued usage.
* To avoid unwanted charges, a billing alert system is available.