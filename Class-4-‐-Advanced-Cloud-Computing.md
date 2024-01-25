# AWS Organizations

## AWS Organizations Overview

* Service that provides central management of AWS accounts
* Centralizes account handling by replicating data to servers in regions that include multiple data centers

## AWS Organizations Features

* Central Control
  * Add or create AWS accounts and manage all account permissions from a single center.

* Resource Sharing
  * Share resources among accounts within the organization.

* Central Billing Management
  * A single, centralized billing system for all accounts eliminates the need to handle individual billing.

## AWS Organizations Policies

* One of the primary reasons for using the AWS service is its ability to associate policies with accounts.
* Policies specify actions an account is permitted or prohibited from doing.
* The policy is edited as a JSON file. It includes statements and their associated services.

# Cloud Application Design and Architecture

## Running Applications in the Cloud

* To run applications successfully in the cloud, several concepts of application design and architecture need to be implemented.
* The concepts will help mitigate potential flaws and errors.

## App Design Implementation Methods

* Loosely Coupled Microservices
* Suitable Languages
* Statelessness
* Scalability
* Resiliency

# Cloud Computing and Workload Security

## Workload Security

* An IaaS provider is not responsible for the client’s workload security.
* Enterprises must employ their own measures to secure cloud-based workloads.
* Enterprise-wide workload schedules estimate the amount of work needed.

## Reasons for Workload Security

* Why secure workloads?
  * Code and APIs open doorways to new attack vectors.
  * A few lines of code can be enough to cause damage to workloads.
  * Protective agents designed for non-cloud environments are not effective in cloud environments.

* Enterprises must defend their workloads:
  * Knowledge of existing assets in the organization.
  * Reused code can be used for attacks.

## AWS Simple Storage Service

* Simple Storage Service (also known as S3) provides data storage capabilities with scalability options.
* The service can be accessed from the internet, depending on the user’s access permissions.

## S3 Buckets

* The storage service enables users to create buckets and upload files to them.
* The buckets are storage entities that can also be accessed off-premises.
* A bucket can be configured with access permissions.

## AWS Cloudfront

* CloudFront is a content delivery network (CDN) service.
* The service offers secure data delivery in the cloud.
* CloudFront can access the S3 service to deliver stored data.

## Cloudfront Distribution

* CloudFront allows to create distributions with content that can be accessed off-premises.
* Each distribution is assigned a domain name that can be used to locate and view a particular content.
* CloudFront delivers content stored in S3 buckets.

## AWS WAF

* WAF is a firewall that protects web applications.
* Use ACLs to activate protection conditions.
* The WAF prevents common web application exploits.

## WAF ACL

* WAF consists of access control lists that are populated with rules.
* Rule conditions can be based on geographical locations, IPs, and more.
* A newly created ACL can be associated with an AWS resource, such as a CloudFront distribution.

# Related Technologies

## Cloud-Based Technologies

* Related technologies can be grouped into two general categories:
  * Those that rely heavily on cloud computing.
  * Technologies that don’t require cloud computing, but are often included in cloud deployments.

## Big Data

* Big Data consists of storage servers and data-processing devices.
* The method is designed to handle extremely large databases.
* Popular with cloud computing.
* In cloud computing, it requires a high level of scalability.

## Big Data Security Considerations

* Although Big Data technology is not sufficient for security on its own, it is still considered a high-priority method of operation for large volumes of data.
* In-house security teams cannot, on their own, handle such large volumes of data.

## Internet of Things (IoT)

* IoT refers to technology that enables devices to connect to and be operated from the internet.
* Devices are connected to cloud computing infrastructure.
* Internet-based devices typically lack strong encryption methods.
* Devices are rarely patched or updated to prevent attacks.

## Serverless Computing

* Serverless refers to clients that don’t have physical access to the server.
* This method of operation means that the scope of server management will not include clients.
* Serverless services include object storage, load balancers, and more.

## Serverless Computing Security Concerns

* Clients are not able to monitor the system and log information.
* Clients will have no control over the server if it is compromised.
* When a provider is attacked, customer data may be at risk.