# Virtualization in Cloud Computing

## Cloud Computing in a Virtual Environment

* Virtualization is the core of cloud computing.
* It creates a shared resource pool.

## What Is Virtualization?

![What Is Virtualization?](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/What%20is%20Virtualization.png)

* Virtualization involves changing the mindset from physical to logical.
* It creates logical resources called virtual systems in a single physical system.
* A hypervisor manages virtual system resources.

## Hypervisors

* Type 1 runs directly on system hardware.
* Type 2 runs on a host operating system as an application.

## Hypervisor Types

![Hypervisor Types](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/Hypervisor%20Types.png)

* Type 1 Hypervisors
  * Hyper-V (Microsoft)
  * ESXi (VMware)
  * XenServer (Citrix)
  * Proxmox

* Type 2 Hypervisors
  * VirtualBox (Oracle)
  * Workstation (VMware)
  * Parallels

## Additional Virtualization Models

Network  -  Creation of logical networks via logical switches and routers
Storage  -  Grouping storage devices in virtual storage entities
Memory  -  Grouping physical server memory in virtual memory pools
Software  -  Creating virtual computer systems, apps, etc.
Desktop  -  Providing desktop experiences from central servers

## Virtualization Security

* Virtualization in Cloud Security Layers
  * Securing virtualization technology (hypervisor)
  * Securing virtual assets (VMs)

* Cloud Provider Responsibilities
  * Physical infrastructure security
  * Virtualization platform security

* Cloud Customer Responsibilities
  * Virtualized security controls (virtualized host encryption)

* Due to the isolation between client and host, companies offer payment for VM escaping.

# Computing Virtualization

* Code runs on an abstract layer, not directly on hardware.
* Provides flexibility, such as running multiple VMs
* Uses virtual machines and containers

## Cloud Availability Zones

* Regions: Multiple availability zones
* Availability zones (AZ)
  * Geographical (closer is better)
  * Legal, compliance, and corporate policy constraints of where the data resides
  * Costs (different AZs have different rates)
  * Offerings (different AZs have different options)

## AZ Cost Comparison

![AZ Cost Comparison](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/AZ%20Cost%20Comparison.png)

* Prices for VMs are pay as you go.
* When you delete your VM, you only pay for what you used.
* Monthly Calculations:
  * t3.micro (after AWS Free) $0.0104 per 60 min.
  * In US East (Ohio): $0.0104 * 24 hrs. * 30 days will result in 14.976 per 30 days.

## Provider Responsibilities

* Isolation in a multi-tenancy framework
* Infrastructure: Securing the foundational infrastructure and virtualization
* Multi-tenancy is when a single computer or VM is shared between multiple clients.

## Client Responsibilities

* Depends on the service: IaaS or SaaS
* Security settings: Identity management, standard measures
* Monitoring and logging: VM logs, VM status, administrative events, performance status

## Data Center

![Data Center](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/Data%20Center.png)

* A collection of computing and networking devices.
* Devices are placed in a centralized location for more powerful computing capability.
* Devices are typically stacked in racks.

## Data Center Components

* RU/U
* Rack Server
* Raised Floor
* Cold/Hot Aisle
* Desktop Server

## Availability Levels & SLA

* The Five Nines
  * A term describing a service that is available 99.999% of the time

* Service Level Agreement (SLA)
  * An agreement between the service provider and client regarding the provided service features and implementation.

## Data Center & Disaster Recovery

* Redundancy
* Resiliency
* Disaster Recovery
* Data Backups
* AWS Disaster Recovery is a service that aims to reduce potential data loss and downtime.

## Cloud Computing vs. Virtualization

* Virtualization
  * Purpose: Single physical machine for multiple simulated environments
  * Configuration: Based on images
  * Lifespan: Years (long term)
  * Cost:
    * High capital (CAPEX)
    * Low operating (OPEX)

* Cloud Computing
  * Purpose: Pool and automate resources for on-demand use
  * Configuration: Based on templates
  * Lifespan: Maximum of hours to months (short term)
  * Cost:
    * Private: High capital (CAPEX)
    * Low operating (OPEX)
    * Public: Low capital (CAPEX)
    * High operating (OPEX)

# Identity and Access Management

* IAM (identity and access management) is a method of managing user access and client accounts for Amazon Web Services (AWS).
* Enables secure multi-user access
* Provides functional boundaries for users
* IAM for AWS does not require an additional fee.

## AWS IAM Configuration

![AWS IAM Configuration](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/AWS%20IAM%20Config.png)

* The IAM dashboard includes five steps to secure a client account.
* Each step explains what should be done to enhance security.
* Users can be created and placed in groups with access policies.

## IAM Users and Groups

* Users
  * Enable flexibility of development and management
  * Ensure separation of information

* Groups
  * Unify users with similar responsibilities
  * Enable collective access policies

## IAM Roles and Policies

* IAM Roles
* Enable setting resource access permissions for existing identities

* IAM Policies
* Access management objects that can be attached dynamically to IAM identities, such as roles, users, groups, and resources

# Cloud Network Virtualization

## Benefits of Cloud Network Virtualization

* Decreases dependency on physical networks
* Creates virtual network devices (routers, etc.)
* Limits usage to IP addresses for specific subnets

## Network Isolation

* Separation of physical and cloud networks
* Recommended to have three or more isolated networks
* Clients cannot use LANs while working with virtual private networks.

## Software-Defined Networking (SDN)

* Central network control plane management
* Good solution for cloud environments
* Defined by software settings and APIs

## Monitoring & Filtering

* Implemented using packet sniffing
* SDN packets operate like packets in physical networks.
* Discovery of network link failures, inactive servers, etc.
* Allows monitoring of physical machines that host VMs

## Management Infrastructure

* Provider Responsibilities
  * Building a secure network infrastructure
  * Disabling packet sniffing
  * Providing built-in firewall capabilities

* Client Responsibilities
  * Configuring virtual network deployment
  * Configuring the firewall

## AWS Virtual Private Cloud

![AWS Virtual Private Cloud](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/AWS%20Virtual%20Private%20cloud.png)

* A private SDN created within a public cloud
* Provides network separation between resources
* Full control of subnetting, IP ranges, and gateway

# Virtual Appliances

* Software solutions for virtual machines
* Create preconfigured, ready-to-use OSs
* Use Open Virtualization Format (OVF) and Open Virtual Appliance (OVA)
* Unlike virtual appliances, VMs are created with clean OSs that require installation.

## Virtual Appliance Configuration

* Rebuilding
  * OVF can be used for system rebuilding.
  * It avoids the need for full system installation.

* Open Configuration
  * Customers can modify the configuration.
  * Customers can deliver patches and updates.

* Closed Configuration
  * Packaged, maintained, distributed, and updated as a single unit
  * Cannot be customized by clients

## Virtual Appliances in a Cloud Environment

* IaaS
  * VAs are crucial for IaaS, especially regarding file format (OVA, OVF, VMDK).
  * VAs can also be virtualized network devices.

* SaaS
  * VAs provide a direct route when a quick SaaS setup is needed.
  * Prevent the need to redesign large applications

## Virtual Appliance Considerations

* Once the choice is made to use virtual appliances, several parameters should be considered.

* VA or VM?
  * Decide which better suits the organization’s needs.
* Easy app delivery
  * An app library should be built to enable users to access and download apps without assistance.
* Network configuration
  * Determine which network configuration will be used.
* Security
   * Possible VA exploits will depend on the OS in use.
* Combining VAs and containers
  * Packaging and runtime should be considered when combining VAs and containers.

# Containers

## Container Definition

* Standard units of software packaging code and dependencies
* Built and run in Docker environments
* Lightweight and standalone
* Ensure secure implementation of applications
* Docker is a PaaS that uses virtualization to deliver software in containers.

## Container Functions

* Created by running Docker images
* Run Linux and Windows applications
* Don’t run full operating systems
* Multiple containers share one kernel.
* The kernel is software responsible for the operation of system processes, memory, storage, and other functions.

## Containers vs. Virtual Machines

* Containers
  * Multiple containers can run on one machine.
  * Share the OS kernel with other containers
  * Containers take up less space (typically tens of MBs).
  * Startup time is in milliseconds.
  * Require less memory space
  * Process-level isolation, possibly less secure

* Virtual Machines
  * The hypervisor allows multiple VMs to run on a single machine.
  * Include a full copy of an operating system
  * VMs take up more space (typically tens of GBs).
  * Startup time is in minutes.
  * Allocate required memory
  * Fully isolated, more secure

![Containers vs. Virtual Machines](https://github.com/Justin-Boyd/Cloud-Security-Class/blob/main/Images/Containers%20vs%20VMs.png)