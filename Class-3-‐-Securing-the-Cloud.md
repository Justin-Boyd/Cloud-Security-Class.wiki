# Security Challenges in the Cloud

* Cloud computing requires remote access, and the access level must be managed carefully.
* Access to the system should not be overly restrictive but also should not be too loose.

## Security Challenge Considerations

* Users
  * Avoid using the most privileged user.
  * Create users with specific permissions.
* Access
  * Avoid opening multiple access vectors.
  * Use secure access protocols, such as SSH.
* Keys
  * Avoid using passwords for access.
  * Use security keys instead.
* Area restrictions
  * Avoid permitting access for all IP ranges.
  * Consider providing access permissions only for known IPs.

## AWS Security Groups

![AWS Security Groups](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/AWS%20Security%20Groups.png)

* Enable users to allow or restrict access to a certain instance.
* Can be managed by selecting the desired service, protocol, and IP addresses or ranges
* The types and protocols are specified, along with active ports and allowed IP addresses.

## AWS Security Group Creation

![AWS Security Group Creation](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/AWS%20Security%20Group%20Creration.png)

* Inbound and outbound rules can be applied during the creation process.
* Security groups must be linked to an instance to be enforced.
* Rules can be applied to multiple instances or an entire VPC.

# Securing Cloud Networking

## Cloud Network Security Principles

* Layered security  -  Applying the DiD approach to all layers of the cloud environment
* Network control  -  Controlling traffic to and from the application
* Encryption  -  Using end-to-end encryption (IPSEC, SSH, SSL)
* Monitoring  -  Monitoring and auditing user actions via logs and alerts

## SDN Security

* When working with SDN plane separation, you must implement security for each plane.
* After designing the SDN architecture, you must consider security methods.
* The solution should be secure, scalable, and efficient.

## SDN Controller Security Operations

* Securing the controller
  * The brains of network management; prevents gaining control via the controller
* Protecting the controller
  * Monitors controller activity
  * An unavailable controller may cause network failure.
* Trust
  * Data transfer is known to be safe.
  * Ensures proper system operation
* Policy framework
  * Monitors security policy compliance; ensures SDN controllers are doing their jobs
* Forensics and recovery
  * Helps technicians understand what happened, recover, report as necessary, and protect against similar future breaches

# Software-Defined Perimeter

* A software-defined perimeter (SDP) provides an authentication process from outside the application’s platform.
* Without SDP, the authentication must be performed from within the application.

## SDP Weak and Strong Points

* SDP Weaknesses
  * Does not handle mobile network performance issues well
  * Does not monitor activity after authentication

* SDP Strengths
  * Secures mobile access
  * Traffic is monitored after authentication.

## SDP Core Pillars

* Identity-Centric
  * Focuses on user identities rather than IP addresses

* Zero Trust
  * All connection-requesting entities are not trusted before being authenticated.

* Built for the Cloud
  * Designed to work with SDN and prevent unauthorized network access

## SDP Flow

![SDP Flow](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/SDP%20Flow.png)

The user authenticates to the SDP controller, which then informs the user how to connect (encryption, policies, etc.) to the application via VPN.

# Securing Data in the Cloud

## How Data Is Secured in the Cloud

* Management Plane
  * Governs users with direct access to cloud management functions. Access to this layer is denied by default.

* Shared Controls
  * Internal and public controls should be implemented.

* Application Controls
  * Should have built-in access controls

* Cloud Access Security Broker
  * The Cloud Access Security Broker (CASB) acts as a gatekeeper and manages security-related policies.

* URL Filtering
  * Filtering helps identify cloud services that users currently use or try to use.

* Data Loss Prevention Filtering
  * Data Loss Prevention (DLP) monitors outbound data flow for sensitive data.

## Data Security Controls

* Besides cloud availability and performance, security is always a major concern.
* Many types of controls can be used for cloud data security.

* Responsibility
  * Proportionate to the sensitivity of the data
  * Highly sensitive data storage requires a higher level of security.

* Access Control
  * Regulated use of permissions
  * Authorized access only

* Updates
  * Updates keep the cloud service up to date.

# Benefits and Concerns of SECaaS

## Security as a Service (SECaaS)

* Acquired from a service provider
* Provides security services
* Security technologies are based on the client’s subscription.

## SECaaS Potential Benefits

* Based on cloud computing
  * Offers lower service costs, flexibility, and higher levels of resiliency and availability
* No need to hire in-house professionals
  * Costs less than hiring security experts
* Intelligence-sharing
  * Provided to multiple clients simultaneously; enables information-sharing among clients
* Flexibility
  * Supports workplace expansion and migration to the cloud

## SECaaS Potential Concerns

* Visibility
  * Behind-the-scenes operations and data concealment
* Regulation differences
  * Contradictions between global and organizational regulations
* Regulated data-handling
  * Various data-monitoring restrictions
  * Employees can be fully or partially monitored.
* Information leakage
  * Information leakage from one user to another
* Switching providers
  * May result in data loss

## SECaaS Types

* Access Management Services
  * Manage identity systems using access and action policies

* CASB
  * Includes tools that intercept data
  * Connects to different utilities to facilitate threat management

* Web Security
  * Handles real-time software-based protection
  * Prevents unauthorized access to corporate assets

* Email Security
  * Protects against spam and malicious email content
  * Implements email encryption

* Security Assessment
  * Assessments are based on cloud-provider solutions and third-party or customer audits.

* Intrusion Detection and Prevention System
  * An intrusion detection and prevention system (IDPS) is used to detect and prevent suspicious activities that may cause damage to the organization.

* Security Information and Event Management
  * Security information and event management (SIEM) monitors logs and events that originate in networks.

* Encryption and Key Management
  * Encrypts data and manages encryption keys
  * Includes proxies that encrypt sensitive data

* Distributed Denial-of-Service Protection
  * Distributed Denial-of-Service (DDoS) protection is a cloud-based implementation.
  * Handles attacks before they reach the customer

# Cloud Access Security Broker (CASB)

## CASB Tools

* CASB
* A software or service (such as Bitglass) that acts as a gatekeeper and monitors data flow
* Provides techniques for encryption, monitoring, identity management, and more

## CASB API Architecture

![CASB API Architecture](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/CASB%20API%20Architecture.png)

* App monitoring in the organization is done by collecting logs.
* Each application has an API that creates logs for user activity.
* CASB collects the logs and presents the gathered information.

## CASB Proxy Architecture

![CASB Proxy Architecture](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/CASB%20Proxy%20Architecture.png)

* Placed between the user and the apps; similar to a reverse proxy
* Includes rules that specify the type of traffic that can or cannot pass through